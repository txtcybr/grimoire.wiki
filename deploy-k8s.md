Panduan ini disusun dengan tujuan memberikan instruksi langkah demi langkah tentang bagaimana cara membuat cluster kubernetes mulai dari preinstall sampai bisa running di production

## Prepare VM for master plane and worker nodes

##### Install VM as requirements using terraform

Create main.tf

```yaml
module "tan-master1" {
  source                = "../"
  cloudinit_config_file = "${path.module}/cloudinit.yaml"
  network_config_file   = "${path.module}/network.yaml"
  instance_name         = "tan-master1"
  base_volume_name      = "ubuntu-focal.img"
  vcpu                  = 4
  memory_size           = 8
  #rootfs_size           = 20
  #virtio_volume_sizes   = [ 25, 25 ]
  #scsi_volume_sizes     = [ 5, 5 ]
  network_names         = [ "net-20.0.12" ]
  ipv4_address          = [ "20.0.12.100/24" ]
  ipv4_gateway          = "20.0.12.1"
  #ipv4_nameservers      = "1.1.1.1,8.8.8.8"
}

module "tan-master2" {
  source                = "../"
  cloudinit_config_file = "${path.module}/cloudinit.yaml"
  network_config_file   = "${path.module}/network.yaml"
  instance_name         = "tan-master2"
  base_volume_name      = "ubuntu-focal.img"
  vcpu                  = 4
  memory_size           = 8
  #rootfs_size           = 20
  #virtio_volume_sizes   = [ 25, 25 ]
  #scsi_volume_sizes     = [ 5, 5 ]
  network_names         = [ "net-20.0.12" ]
  ipv4_address          = [ "20.0.12.101/24" ]
  ipv4_gateway          = "20.0.12.1"
  #ipv4_nameservers      = "1.1.1.1,8.8.8.8"
}

module "tan-master3" {
  source                = "../"
  cloudinit_config_file = "${path.module}/cloudinit.yaml"
  network_config_file   = "${path.module}/network.yaml"
  instance_name         = "tan-master3"
  base_volume_name      = "ubuntu-focal.img"
  vcpu                  = 4
  memory_size           = 8
  #rootfs_size           = 20
  #virtio_volume_sizes   = [ 25, 25 ]
  #scsi_volume_sizes     = [ 5, 5 ]
  network_names         = [ "net-20.0.12" ]
  ipv4_address          = [ "20.0.12.102/24" ]
  ipv4_gateway          = "20.0.12.1"
  #ipv4_nameservers      = "1.1.1.1,8.8.8.8"
}

module "tan-worker1" {
  source                = "../"
  cloudinit_config_file = "${path.module}/cloudinit.yaml"
  network_config_file   = "${path.module}/network.yaml"
  instance_name         = "tan-worker1"
  base_volume_name      = "ubuntu-focal.img"
  vcpu                  = 8
  memory_size           = 16
  #rootfs_size           = 20
  #virtio_volume_sizes   = [ 25, 25 ]
  #scsi_volume_sizes     = [ 5, 5 ]
  network_names         = [ "net-20.0.12" ]
  ipv4_address          = [ "20.0.12.103/24" ]
  ipv4_gateway          = "20.0.12.1"
  #ipv4_nameservers      = "1.1.1.1,8.8.8.8"
}

module "tan-worker2" {
  source                = "../"
  cloudinit_config_file = "${path.module}/cloudinit.yaml"
  network_config_file   = "${path.module}/network.yaml"
  instance_name         = "tan-worker2"
  base_volume_name      = "ubuntu-focal.img"
  vcpu                  = 8
  memory_size           = 16
  #rootfs_size           = 20
  #virtio_volume_sizes   = [ 25, 25 ]
  #scsi_volume_sizes     = [ 5, 5 ]
  network_names         = [ "net-20.0.12" ]
  ipv4_address          = [ "20.0.12.104/24" ]
  ipv4_gateway          = "20.0.12.1"
  #ipv4_nameservers      = "1.1.1.1,8.8.8.8"

```

Run Command 

```bash
# Init Terraform
terraform init
```

```bash
# Create Instances based on main.tf
terraform apply
```

##### Jalankan command berikut jika terjadi kesalahan  konfigurasi pada VM instances yang telah dibuat

```bash
# Delete Instances based on main.tf
terraform destroy
```
---

### Preinstall (Execute on all nodes[master and worker])

##### Update Ubuntu Packages

```bash
apt-get update && apt-get upgrade -y --with-new-pkgs
apt-get install -y apt-transport-https ca-certificates curl gnupg lsb-release
```

##### Disable swap
```
sudo sed -i '/swap/ s/^/#/' /etc/fstab
sudo swapoff -a
```

Pastikan swap di `/etc/fstab` sudah di-comment

```
grep swap /etc/fstab
# /dev/sdb      none    swap    sw,comment=cloudconfig  0       0
```

Add `overlay` & `br_netfilter` module
```
cat <<EOF | tee /etc/modules
overlay
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter
```

Add sysctl params
```
cat <<EOF | tee /etc/sysctl.d/99-sysctl.conf
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-arptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.conf.all.rp_filter         = 1
EOF

sysctl --system
```

Update `/etc/hosts` pada setiap node Kubernetes seperti contoh berikut ini
```
10.3.8.11 pod8-master1 master1
10.3.8.12 pod8-master2 master2
10.3.8.13 pod8-master3 master3
10.3.8.21 pod8-worker1 worker1
10.3.8.22 pod8-worker2 worker2
```

#### Install Depedencies

Step ini telah diverifikasi pada OS Ubuntu versi 20.04 dan 18.04 dengan versi Kubernetes dibawah 1.24. Tidak diperkenankan mengikuti panduan ini apabila spesifikasi tidak sesuai

##### 1.2 Install Docker Sebagai CRI

Langsung saja kita menginstall dari repository ubuntu archive
> Note: Untuk instalasi jalankan menggunakan user root karena butuh HTTP proxy
```
http_proxy="http://REPLACE_ME" https_proxy="http://REPLACE_ME" apt-get update
http_proxy="http://REPLACE_ME" https_proxy="http://REPLACE_ME" apt-get install docker.io containerd
```

Kemudian buat konfigurasi file `daemon.json`
```
cat << "EOF" > /etc/docker/daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
  "max-size": "100m",
  "max-file": "2"
  },
  "storage-driver": "overlay2"
}
EOF
```

Selanjutnya buat file yang berisikan environment HTTP proxy agar bisa pull image dari Internet

```bash
mkdir  /etc/systemd/system/docker.service.d/
```

```
cat << "EOF" > /etc/systemd/system/docker.service.d/http-proxy.conf
[Service]
Environment="HTTP_PROXY=http://REPLACE_ME"
Environment="HTTPS_PROXY=http://REPLACE_ME"
Environment="NO_PROXY=localhost,127.0.0.1,10.96.0.1,10.96.0.10,169.254.20.10"
EOF
```

Apply new changes
```
sudo systemctl daemon-reload
sudo systemctl restart docker.service
sudo systemctl status docker.service
```

##### 1.3 Install Kubernetes Packages
> Note: Untuk instalasi jalankan menggunakan user root karena butuh HTTP proxy

Tambahkan repository Kubernetes
```
# Add GPG Key
http_proxy="http://REPLACE_ME" https_proxy="http://REPLACE_ME" \
wget -qO - https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -

# Add Sources List
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list

# Update Repo
http_proxy="http://REPLACE_ME" https_proxy="http://REPLACE_ME" apt-get update
```

Sebelum menginstall ada baiknya kita mengecek versi update dari patch-nya
```
http_proxy="http://REPLACE_ME" https_proxy="http://REPLACE_ME" \
apt-cache policy kubeadm
```

Install Kubernetes packages dengan spesifik versi seperti contoh berikut
```
http_proxy="http://REPLACE_ME" https_proxy="http://REPLACE_ME" \
apt-get install \
kubelet=1.15.9-00 \
kubeadm=1.15.9-00 \
kubectl=1.15.9-00
```

Disable auto update Kubernetes packages
```
sudo apt-mark hold kubelet kubeadm kubectl
```

Setelah ini Anda sudah siap untuk membuat klaster Kubernetes

---

##### Remove or Reset Kubernetes Cluster
Jika terjadi kesalahan saat melakukan setup cluster, bisa lakukan reset dengan cara berikut:

Run this command in all node

```bash
# kubernetes reset command (execute line by line)
kubeadm reset -f
rm -rf /etc/cni /etc/kubernetes /var/lib/etcd /var/lib/kubelet /var/run/kubernetes ~/.kube/* /var/log/containers/* /var/log/pods/*
iptables -F && iptables -X; iptables -t nat -F && iptables -t nat -X; iptables -t raw -F && iptables -t raw -X; iptables -t mangle -F && iptables -t mangle -X

# Jalankan jika container yang diinstall menggunakan containerd
for i in $(crictl --runtime-endpoint unix:///run/containerd/containerd.sock ps -a | awk 'NR>1{print$1}'); do crictl --runtime-endpoint unix:///run/containerd/containerd.sock rm $i; done
for i in $(ctr -n k8s.io container ls | awk 'NR>1{print$1}'); do ctr -n k8s.io container rm $i; done
reboot
```
---

## Setup Kubernetes Cluster Master and Worker Node

1\. Create kubeadm-config
```bash
nano kubeadm-config
---
apiVersion: kubeadm.k8s.io/v1beta2
kind: ClusterConfiguration
networking:
  podSubnet: "10.244.0.0/16"
kubernetesVersion: "v1.15.9"
controlPlaneEndpoint: "tan-vip:6443"
apiServer:
  certSANs:
    - "10.3.8.100"
	- "tan-vip"
---
```

2\. Init node master1 as Control Plane

```bash
kubeadm init --config=kubeadm-config.yaml --upload-certs 
# Save Join master and worker commands
```

3\. Save join command and then copy kube config file 

```bash
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
```

4\. Apply Calico CNI
```bash
kubectl apply -f https://github.com/tassamoo/grimoire/blob/main/manifest/calico-3.9.yaml
```

5\. Wait until the node state is ready
```bash
kubectl get nodes
kubectl get all -o wide -A
```


## Cluster Expansion Add New Node

Panduan ini disusun dengan tujuan memberikan instruksi langkah demi langkah tentang bagaimana menambahkan node baru ke kluster Kubernetes yang telah di-set up menggunakan Kubeadm.

#### Prerequisites

Sebelum menambahkan node baru ke klaster Anda perlu menginstal depedencies-nya terlebih dahulu dengan mengikuti panduan berikut:
- [Install Kubernetes Dependencies Packages](https://book.btech.id/books/bri/page/sop-install-kubernetes-dependencies-packages)

#### Add New Control Plane

##### 1.1 Membuat Join Command
Jalankan command dibawah pada salah satu control plane node untuk mendapatkan join command.
> Note: Copy hasil outputnya dan simpan sementara pada notepad
```
echo "$(kubeadm token create --print-join-command) \
--control-plane \
--certificate-key \
$(kubeadm init phase upload-certs --upload-certs | grep -vw -e certificate -e Namespace)"
```

##### 1.2 Join New Control Plane Node
Pastekan command dari hasil output command sebelumnya pada control plane yang baru ingin ditambahkan ke klaster contoh commandnya seperti dibawah ini
> Note: `REPLACE_ME` dengan address/domain loadbalancer kube-apiserver
```
kubeadm join REPLACE_ME:6443 \
--token cocvth.qfu28owqcwv5bliy \
--discovery-token-ca-cert-hash sha256:95811d6dfcaec9de08ff5977d1cb44477ca49ba860adb681f2fd8baf8ff48ff4 \
--control-plane \
--certificate-key b4d0dc4b398f04339cf41afa54530c20616ac690af6fbceebc44a26d37e5a3e9
```

##### 1.3 Using Kube Config
Copy Kube config ke homedir
```
mkdir .kube/
sudo cp /etc/kubernetes/admin.conf .kube/config
sudo chown $USER:$USER .kube/config
sudo chmod 400 .kube/config
```

##### 1.4 Verifikasi
Verifikasi dan pastikan node sudah ready
```
kubectl get nodes -o wide
```

Pastikan role yang diterima node baru adalah `control-plane` atau `master`

```
NAME               STATUS   ROLES        AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION      CONTAINER-RUNTIME
jh-k8s-master001   Ready    master       61d   v1.15.9   10.21.0.11    <none>        Ubuntu 20.04.6 LTS   5.4.0-153-generic   docker://20.10.21
jh-k8s-master002   Ready    master       61d   v1.15.9   10.21.0.12    <none>        Ubuntu 20.04.6 LTS   5.4.0-153-generic   docker://20.10.21
jh-k8s-master003   Ready    master       10m   v1.15.9   10.21.0.13    <none>        Ubuntu 20.04.6 LTS   5.4.0-153-generic   docker://20.10.21
jh-k8s-worker001   Ready    worker       61d   v1.15.9   10.21.0.14    <none>        Ubuntu 20.04.6 LTS   5.4.0-153-generic   docker://20.10.21
jh-k8s-worker002   Ready    worker       61d   v1.15.9   10.21.0.15    <none>        Ubuntu 20.04.6 LTS   5.4.0-153-generic   docker://20.10.21
jh-k8s-worker003   Ready    worker       61d   v1.15.9   10.21.0.16    <none>        Ubuntu 20.04.6 LTS   5.4.0-153-generic   docker://20.10.21
jh-k8s-worker004   Ready    worker       61d   v1.15.9   10.21.0.17    <none>        Ubuntu 20.04.6 LTS   5.4.0-153-generic   docker://20.10.21
jh-k8s-worker005   Ready    monitoring   61d   v1.15.9   10.21.0.18    <none>        Ubuntu 20.04.6 LTS   5.4.0-153-generic   docker://20.10.21
```

#### Add New Worker Nodes

##### 2.1 Join New Control Plane Node
Jalankan command dibawah pada salah satu control plane node untuk mendapatkan join command.
> Note: Copy hasil outputnya dan simpan sementara pada notepad
```
kubeadm token create --print-join-command
```

##### 2.1 Join New Control Plane Node
Pastekan command dari hasil output command sebelumnya pada worker yang baru ingin ditambahkan ke klaster contoh commandnya seperti dibawah ini
> Note: `REPLACE_ME` dengan address/domain loadbalancer kube-apiserver
```
kubeadm join REPLACE_ME:6443 \
--token u7v3sl.yipc7hu640usw9uw \
--discovery-token-ca-cert-hash sha256:95811d6dfcaec9de08ff5977d1cb44477ca49ba860adb681f2fd8baf8ff48ff4
```

##### 2.3 Verifikasi
Verifikasi dan pastikan node sudah ready
```
kubectl get nodes -o wide
```




## Kubernetes High Availability
To ensure the cluster remains accessible at all times, we need to set up a Load Balancer for each control plane or master node. This way, we can maintain access to the cluster even if one of the nodes goes down.

**Install Haproxy & Keepalived**
```bash
apt-get install -y haproxy keepalived
```

**Create Config for keepalived**
```bash
nano /etc/keepalived/keepalived.conf
```


master-1 config
```yaml
global_defs {
    router_id LVS_DEVEL
    enable_script_security
}
vrrp_script check_apiserver {
  script "/etc/keepalived/check_apiserver.sh"
  interval 3
  weight -2
  fall 10
  rise 2
}

vrrp_instance k8s-apiserver-vip {
    state MASTER
    interface ens3
    virtual_router_id 51
    priority 101
    authentication {
        auth_type PASS
        auth_pass Tru$tNo1
    }
    virtual_ipaddress {
        10.3.8.100/24
    }
    track_script {
        check_apiserver
    }
}
```

master-2
```yaml
global_defs {
    router_id LVS_DEVEL
    enable_script_security
}
vrrp_script check_apiserver {
  script "/etc/keepalived/check_apiserver.sh"
  interval 3
  weight -2
  fall 10
  rise 2
}

vrrp_instance k8s-apiserver-vip {
    state MASTER
    interface ens3
    virtual_router_id 51
    priority 100
    authentication {
        auth_type PASS
        auth_pass Tru$tNo1
    }
    virtual_ipaddress {
        10.3.8.100/24
    }
    track_script {
        check_apiserver
    }
}

```

master-3
```yaml
global_defs {
    router_id LVS_DEVEL
    enable_script_security
}
vrrp_script check_apiserver {
  script "/etc/keepalived/check_apiserver.sh"
  interval 3
  weight -2
  fall 10
  rise 2
}

vrrp_instance k8s-apiserver-vip {
    state MASTER
    interface ens3
    virtual_router_id 51
    priority 99
    authentication {
        auth_type PASS
        auth_pass Tru$tNo1
    }
    virtual_ipaddress {
        10.3.8.100/24
    }
    track_script {
        check_apiserver
    }
}

```

---

##### Create config for Haproxy
```yaml
frontend apiserver
        bind *:8443
        mode tcp
        option tcplog
        default_backend apiserver

backend apiserver
        option httpchk GET /healthz
        http-check expect status 200
        mode tcp
        option ssl-hello-chk
        balance roundrobin
        server pod8-master1 10.3.8.11:6443 check fall 3 rise 2
        server pod8-master2 10.3.8.12:6443 check fall 3 rise 2
        server pod8-master3 10.3.8.13:6443 check fall 3 rise 2

listen http-ingress
  mode tcp
  bind *:80
  option tcplog
  balance roundrobin
        server pod8-master1 10.3.8.11:8085 check fall 3 rise 2

listen https-ingress
  mode tcp
  bind *:443
  option tcplog
  balance roundrobin
        server pod8-master1 10.3.8.11:4435 check fall 3 rise 2
```

**To make changes applied restart the services**
```bash
systemctl restart haproxy keepalived
```

**Test High Availability**

disable keepalived on one of the control-plane or master nodes
```bash
systemctl disable keepalived
```

check whether the virtual IP is moving to other control-plane or master nodes
```bash 
ip a show ens3
```
---

# Test Cluster by creating simple deployment
1\. Make deployment by creating manifests file for deployment and service

```bash
mkdir manifests
nano deploy-pod.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: btech-testpod-samu
  namespace: btech-samu
spec:
  replicas: 1
  selector:
    matchLabels:
      app: btech-testpod-samu
  template:
    metadata:
      labels:
        app: btech-testpod-samu
    spec:
      containers:
      - name: nginx
        image: nginx:1.19
        ports:
        - containerPort: 80
      nodeName: k9adm-pod8-worker1
```

```bash
nano service-pod.yaml
```

```bash
apiVersion: v1
kind: Service
metadata:
  name: btech-testsvc-samu
  namespace: btech-samu
spec:
  type: NodePort
  selector:
    app: btech-testpod-samu
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30007
```

2\. Apply manifests
```bash
kubectl apply -f deploy-pod.yaml
kubectl apply -f service-pod.yaml

or

kubectl apply -f ./ #to apply manifest from one directory
```

3\. Test hit using curl
```bash
curl 10.3.8.21:30007 #from IP with nodeName: k9adm-pod8-worker1 or node IP from worker 1 
```
