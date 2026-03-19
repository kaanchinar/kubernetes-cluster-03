# Kubernetes Cluser setup

Requirements: `TASK.md`da qeyd olunub
- Kubeadm versiya: v1.32.13
- Calico: v3.29.7

## 0. Server provisioning

Ilk once k8s nodelari run edecek hostlari provision etmeliyik. Provisioning ucun libvirt backendli Vagrant istifade edirem. Configler ve provision scriptleri `Vagrantfile` icinde var.

K8s nodelari ucun 3 server lazimdir:
- 1 master `master` hostname
- 2 worker `worker1` `worker2` hostname

### 0.1 CRI ve kubeadm setup

CRI olaraq `containerd` istifade edilir, her iki servis de provisioning prosesinde install edilir ve systemd servisleri initialize edilir.

## K8s initialization

Bunun ucun men `kubeadm` istifade edirem. Butun nodelarda onceden qurulub. Ilk addim olaraq `master`da init commandi run olunur:
```bash
sudo kubeadm init   --apiserver-advertise-address=10.0.0.10 --pod-network-cidr=192.168.0.0/16
```
Burda Kubeadm-nin default gateway devicei goturmemesi ucun private network gatewayimizi kubeadm-e promote edirik.
![alt text](images/image.png)

## Calico CNI installation

1. Operator manifesti install edirik:
```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.7/manifests/tigera-operator.yaml
```
2. Calico ucun lazimi resruslari apply edirik.
```bash
curl https://raw.githubusercontent.com/projectcalico/calico/v3.29.7/manifests/custom-resources.yaml -O
```
Vagrant mühitində node-larda bir neçə şəbəkə interfeysi olduğuna görə Calico default autodetection ilə yanlış interface seçə bilər. Bu səbəbdən CNI initialize olmur və node NotReady qala bilir. Problemi həll etmək üçün Calico Installation resursunda düzəliş etmək lazımdır bizim networka uygun.
```yaml
# This section includes base Calico installation configuration.
# For more information, see: https://docs.tigera.io/calico/latest/reference/installation/api#operator.tigera.io/v1.Installation
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  # Configures Calico networking.
  calicoNetwork:
    nodeAddressAutodetectionV4:
      interface: eth1
    ipPools:
    - name: default-ipv4-ippool
      blockSize: 26
      cidr: 192.168.0.0/16
      encapsulation: VXLANCrossSubnet
      natOutgoing: Enabled
      nodeSelector: all()

---

# This section configures the Calico API server.
# For more information, see: https://docs.tigera.io/calico/latest/reference/installation/api#operator.tigera.io/v1.APIServer
apiVersion: operator.tigera.io/v1
kind: APIServer
metadata:
  name: default
spec: {}
```
Daha sonra apply edirik.
```bash
kubectl create -f custom-resources.yaml
```

Verify edirik:
```bash
kubectl get pods -n calico-system
```
![alt text](images/image-1.png)

## Worker nodelarin join edilmesi

Master node-da workerlari join etmek ucun token generate edirik ve her 2 workerda apply edirik outputu
```bash
kubeadm token create --print-join-command
```
![alt text](images/image-2.png)

![alt text](images/image-3.png)

**Loglar**
![alt text](images/image-4.png)
Calico API server ilk merhelede kube-apiserver loglarında projectcalico.org APIService ucun temp 503/connection refues warnlari gorunur. ApiServer Ready olduqdan sonra warn hell olur.
![alt text](images/image-5.png)

## Version upgrade 1.34.X

Versiya upgradei ucun 1.32 -> 1.33 -> 1.34 update olunmalidir. Once repo paketini unhold etmeliyik:
```bash
sudo apt-mark unhold kubeadm
```

Sonra `/etc/apt/sources.list.d/kubernetes.list` faylinda version bump edirik.
```
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /
```
Son olaraq repo update, yeni kubeadm install ve apt hold edirik
```bash
sudo apt update 
sudo apt install kubeadm -y
sudo apt-mark hold kubeadm
```

Daha sonra `kubeadm upgrade` ile nodelari update edirik, once plan ile changeleri preview.
![alt text](images/image-6.png)

Son olaraq `kubeadm upgrade apply v1.33.9` ile upgradei nodelarda apply edirik.
![alt text](images/image-7.png)

**Worker nodelarin upgrade olunmasi**
Ilk once `master` nodeda upgrade olacaq nodeu drain edirik:

```bash
kubectl drain worker1 --ignore-daemonsets --delete-emptydir-data
```
![alt text](images/image-8.png)
 
Master nodeda oldugu kimi `/etc/apt/sources.list.d/kubernetes.list`den version bump edirik.
Daha sonra master nodeda oldugu kimi `kubeadm` ve `kubectl` paketlerini upgrade edirik. Son olaraq daemon reload edirik yeni kubectl servisine.
```bash
sudo apt-mark unhold kubelet kubectl kubeadm
sudo apt update
sudo apt install -y kubelet kubectl kubeadm
sudo apt-mark hold kubelet kubectl kubeadm
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```
Son olaraq masterda worker node yeniden qaytaririq.
```bash
kubectl uncordon worker1
kubectl get nodes
```
![alt text](images/image-9.png)
Eyni addimi `worker2` ucun de apply etdikden sonra nodelar ikisi de 1.33.9 surumune update olacaq.
![alt text](images/image-10.png)

**Eyni proseduru 1.33 -> 1.34 ucun de edirik**
![alt text](images/image-11.png)
![alt text](images/image-12.png)
![alt text](images/image-13.png)

## Final status

![alt text](images/image-14.png)