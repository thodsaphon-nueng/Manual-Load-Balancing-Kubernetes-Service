# Manual Load Balancing  Kubernetes Service

## ภาพรวม

แล็บนี้จะแสดงการทำงานของ Kubernetes Service ในระดับต่ำ โดยการสร้าง load balancing ด้วยตัวเองใน 2 แบบคือ **iptables** และ **IPVS** เพื่อให้เข้าใจกลไกการทำงานที่ kube-proxy ใช้ในการกระจายการรับส่งข้อมูลไปยัง pod ต่างๆ

## วัตถุประสงค์การเรียนรู้

- เข้าใจการทำงานภายในของ Kubernetes Service
- เปรียบเทียบวิธีการทำ load balancing แบบ iptables กับ IPVS
- เรียนรู้การตั้งค่า load balancing rules ด้วยตัวเอง
- สังเกตการกระจายการรับส่งข้อมูลไปยัง backend pod ต่างๆ

## สิ่งที่ต้องเตรียม

- ติดตั้ง Minikube แล้ว
- ตั้งค่า kubectl เรียบร้อย
- เข้าใจพื้นฐานของ Kubernetes pods และ services
- ความรู้พื้นฐานเกี่ยวกับ Linux networking

## การตั้งค่าแล็บ

### 1. เริ่มต้น Minikube

```bash
minikube start --driver=docker --container-runtime=containerd
```

### 2. สร้างทดสอบ Pods


```bash
kubectl apply -f pods.yaml
kubectl wait --for=condition=Ready pod --all --timeout=60s
```

### 3. ดู IP Address ของ Pod

```bash
kubectl get pod web1 -o jsonpath='{.status.podIP}'
kubectl get pod web2 -o jsonpath='{.status.podIP}'
kubectl get pod web3 -o jsonpath='{.status.podIP}'
```
<img width="1912" height="478" alt="Image" src="https://github.com/user-attachments/assets/ec9cb579-e998-47f4-ab61-d4ce75bed512" />

## ส่วนที่ 1: Load Balancing แบบ iptables

### เข้าสู่ Minikube Node

```bash
minikube ssh
```

### ตั้งค่า Environment Variables

```bash
export SERVICE_IP="10.96.1.100"
export WEB1_IP="10.244.0.3"  # เปลี่ยนเป็น IP จริงของ pod
export WEB2_IP="10.244.0.4"
export WEB3_IP="10.244.0.5"
```

### สร้าง iptables Rules

```bash
# สร้าง custom chain สำหรับ service ของเรา
sudo iptables -t nat -N KUBE-SVC-TEST

# เปลี่ยนเส้นทางการรับส่งข้อมูลที่มุ่งหน้าไป service IP ไปยัง custom chain
sudo iptables -t nat -A OUTPUT -d ${SERVICE_IP} -p tcp --dport 80 -j KUBE-SVC-TEST

# กฎการทำ load balancing โดยใช้ statistical matching
sudo iptables -t nat -A KUBE-SVC-TEST -m statistic --mode nth --every 3 --packet 0 -p tcp --dport 80 -j DNAT --to-destination ${WEB1_IP}:80
sudo iptables -t nat -A KUBE-SVC-TEST -m statistic --mode nth --every 3 --packet 0 -p tcp --dport 80 -j DNAT --to-destination ${WEB2_IP}:80
sudo iptables -t nat -A KUBE-SVC-TEST -p tcp --dport 80 -j DNAT --to-destination ${WEB3_IP}:80

# เปิดใช้งาน MASQUERADE สำหรับการส่งข้อมูลกลับ
sudo iptables -t nat -A POSTROUTING -j MASQUERADE

# เพิ่ม service IP ให้กับ loopback interface
sudo ip addr add ${SERVICE_IP}/32 dev lo
```

### ตรวจสอบการตั้งค่า iptables

```bash
sudo iptables -t nat -L KUBE-SVC-TEST -n --line-numbers
```

### ทดสอบ Load Balancing

```bash
# ทดสอบ service IP (ควรกระจายไปยัง pod ต่างๆ)
curl -s http://${SERVICE_IP}:80

# ทดสอบ pod แต่ละตัว
curl $WEB1_IP
curl $WEB2_IP
curl $WEB3_IP
```
<img width="1912" height="611" alt="Image" src="https://github.com/user-attachments/assets/9d505f5b-c709-48fd-a21d-1e5b780f0fdf" />

### ล้างข้อมูล iptables Rules

```bash
# ลบ OUTPUT rule
sudo iptables -t nat -D OUTPUT -d 10.96.1.100 -p tcp --dport 80 -j KUBE-SVC-TEST

# ล้าง chain rules
sudo iptables -t nat -F KUBE-SVC-TEST

# ลบ chain
sudo iptables -t nat -X KUBE-SVC-TEST

# ลบ loopback IP
sudo ip addr del 10.96.1.100/32 dev lo

# ล้าง connection tracking
sudo conntrack -F

# ตรวจสอบว่าล้างข้อมูลเรียบร้อยแล้ว
sudo iptables -t nat -L OUTPUT -n | grep KUBE-SVC-TEST
ip addr show lo | grep 10.96.1.100
```

## ส่วนที่ 2: Load Balancing แบบ IPVS

### ติดตั้งเครื่องมือ IPVS

```bash
sudo apt install ipvsadm
```

### โหลด IPVS Kernel Modules

```bash
sudo modprobe ip_vs
sudo modprobe ip_vs_rr
sudo modprobe ip_vs_wrr
sudo modprobe ip_vs_sh
sudo modprobe ip_vs_lc
```

### ตั้งค่า IPVS Load Balancing

```bash
# ล้าง IPVS rules ที่มีอยู่
sudo ipvsadm -C

# สร้าง virtual service ด้วย round-robin scheduling
sudo ipvsadm -A -t ${SERVICE_IP}:80 -s rr

# เพิ่ม real servers (backend pods)
sudo ipvsadm -a -t ${SERVICE_IP}:80 -r ${WEB1_IP}:80 -m
sudo ipvsadm -a -t ${SERVICE_IP}:80 -r ${WEB2_IP}:80 -m
sudo ipvsadm -a -t ${SERVICE_IP}:80 -r ${WEB3_IP}:80 -m

# เพิ่ม service IP ให้กับ loopback interface
sudo ip addr add ${SERVICE_IP}/32 dev lo
```

### ตรวจสอบการตั้งค่า IPVS

```bash
sudo ipvsadm -Ln
```

### ทดสอบ IPVS Load Balancing

```bash
curl -s http://${SERVICE_IP}:80
```
<img width="1912" height="727" alt="Image" src="https://github.com/user-attachments/assets/1d57c789-bacf-499b-b416-dda542fb7970" />

### ล้างข้อมูลการตั้งค่า IPVS

```bash
sudo ipvsadm -C
sudo ip addr del 10.96.1.100/32 dev lo
```

## ความแตกต่างหลัก: iptables กับ IPVS

| ด้าน | iptables | IPVS |
|------|----------|------|
| **ประสิทธิภาพ** | ดีสำหรับขนาดเล็ก | ดีกว่าสำหรับขนาดใหญ่ |
| **ความสามารถในการขยาย** | ความซับซ้อน O(n) | ความซับซ้อน O(1) |
| **อัลกอริทึม Load Balancing** | จำกัด (random, round-robin ผ่าน statistics) | หลายอัลกอริทึม (rr, wrr, lc, wlc, sh, dh) |
| **การติดตาม Connection** | ใช้ netfilter conntrack | มี connection tracking ในตัว |
| **Kernel Module** | ส่วนหนึ่งของ netfilter | โมดูล IPVS เฉพาะ |
| **การจัดการ Rule** | กฎแบบ chain | แบบจำลอง virtual server/real server |

## การทำความเข้าใจ Load Balancing

### iptables Statistical Matching

ตัวเลือก `--mode nth --every 3 --packet 0` ทำงานดังนี้:
- ทุกๆ packet ที่ 3 (เริ่มจาก packet 0) ไปยัง web1
- ทุกๆ packet ที่ 3 (เริ่มจาก packet 0, หลังจากกฎ web1) ไปยัง web2
- packet ที่เหลือทั้งหมดไปยัง web3

### IPVS Round Robin

IPVS round-robin (`-s rr`) กระจาย request อย่างเป็นลำดับไปยัง backend ที่มีทั้งหมด ให้การทำ round-robin load balancing ที่แท้จริง

## การแก้ไขปัญหา

### ปัญหาที่พบบ่อย

1. **เข้าถึง Pod IP ไม่ได้**: ตรวจสอบว่ากำลังรันคำสั่งภายใน minikube SSH
2. **กฎ iptables ไม่ทำงาน**: ตรวจสอบว่ามี MASQUERADE rule อยู่
3. **IPVS โหลดไม่ได้**: ตรวจสอบว่าโหลด kernel modules แล้วด้วย `lsmod | grep ip_vs`
4. **Service IP ไม่ตอบสนอง**: ตรวจสอบว่าได้เพิ่ม IP ให้กับ loopback interface แล้ว

### คำสั่งสำหรับ Debug

```bash
# ตรวจสอบ iptables NAT rules
sudo iptables -t nat -L -n -v

# ตรวจสอบการตั้งค่า IPVS
sudo ipvsadm -Ln --stats

# ตรวจสอบ network interfaces
ip addr show

# ตรวจสอบ kernel modules ที่โหลดแล้ว
lsmod | grep ip_vs

# ตรวจสอบ connections
sudo netstat -tulpn | grep :80
```




