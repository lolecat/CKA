> #### To-Do :
> - [ ] Clean up and format this doc
> - [ ] Add some details and explanations
> - [ ] Add a "summary script" at the end, to one shot all the steps 

---

Versions used:

Host:   
Ubuntu : 24.04.3 LTS  
Kernel version : 6.14  
Init system : systemd  

Programs :  
Containerd : [v2.3.1](https://github.com/containerd/containerd/releases/tag/v2.3.1)  
Runc : [v1.4.2](https://github.com/opencontainers/runc/releases/tag/v1.4.2)  
Nerdctl: [v2.3.1](https://github.com/containerd/nerdctl/releases/tag/v2.3.1)  
CNI Plugins: [v1.9.1](https://github.com/containernetworking/plugins/releases/tag/v1.9.1)  
Kubelet : [v1.36.1](https://kubernetes.io/releases/download/)  
Crictl: [v1.36.0](https://github.com/kubernetes-sigs/cri-tools/releases/tag/v1.36.0)  
Kubeletctl : [v1.13](https://github.com/cyberark/kubeletctl/releases/tag/v1.13)

---

Enable IPv4 packet forwarding

```bash
# sysctl params required by setup, params persist across reboots
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward = 1
EOF

# Apply sysctl params without reboot
sudo sysctl --system
```
---

Download and install containerd : 

```bash
CONTAINERD_VERSION=2.3.1

curl -fsSLO "https://github.com/containerd/containerd/releases/download/v${CONTAINERD_VERSION?}/containerd-${CONTAINERD_VERSION?}-linux-amd64.tar.gz"

sudo tar xzvofC "containerd-${CONTAINERD_VERSION?}-linux-amd64.tar.gz" /usr/local


# Download the systemd unit file to run containerd as a systemd service

sudo wget -P /etc/systemd/system "https://raw.githubusercontent.com/containerd/containerd/v${CONTAINERD_VERSION?}/containerd.service"

# Reload the services config, and enable the containerd service at boot
sudo systemctl daemon-reload
sudo systemctl enable --now containerd.service
```

---

Download and install runc :

```bash
RUNC_VERSION=v1.4.2

curl -fsSLO "https://github.com/opencontainers/runc/releases/download/${RUNC_VERSION?}/runc.amd64"

sudo install -m 755 runc.amd64 /usr/local/sbin/runc
```

Configure containerd to use the systemd cgroup driver with runc : 

```bash
sudo mkdir -p /etc/containerd/ && cat <<EOF | sudo tee /etc/containerd/config.toml
version = 3

[plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runc.options]
SystemdCgroup = true
EOF

sudo systemctl restart containerd.service
```

Download and install nerctl :

```bash
NERDCTL_VERSION=2.3.1

curl -fsSLO "https://github.com/containerd/nerdctl/releases/download/v${NERDCTL_VERSION?}/nerdctl-${NERDCTL_VERSION?}-linux-amd64.tar.gz"

tar xzvof "nerdctl-${NERDCTL_VERSION?}-linux-amd64.tar.gz"

sudo install -m 755 nerdctl /usr/local/bin

nerdctl completion bash | sudo tee /etc/bash_completion.d/nerdctl
```
---

Download CNI Plugins :
```bash
CNI_PLUGINS_VERSION=v1.9.1

curl -fsSLO "https://github.com/containernetworking/plugins/releases/download/${CNI_PLUGINS_VERSION?}/cni-plugins-linux-amd64-${CNI_PLUGINS_VERSION?}.tgz"

sudo mkdir -p /opt/cni/bin

sudo tar xzvofC "cni-plugins-linux-amd64-${CNI_PLUGINS_VERSION?}.tgz" /opt/cni/bin
```
---

Download and install Kubelet :

```bash
KUBE_VERSION=v1.36.1

curl -fsSLO "https://dl.k8s.io/${KUBE_VERSION?}/bin/linux/amd64/kubelet"

sudo install -m 755 kubelet /usr/local/bin
```

Create the Kubelet's service file :

```bash
sudo cat <<EOF | sudo tee /etc/systemd/system/kubelet.service
[Unit]
Description=Kubernetes Kubelet
Documentation=https://kubernetes.io
After=containerd.service
Requires=containerd.service

[Service]
Type=notify

ExecStart=/usr/local/bin/kubelet --config-dir=/var/lib/kubelet/config.d/

ExecStartPre=-/bin/mkdir -p /var/lib/kubelet/config.d/

Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF
```


Create a config file for the container runtime binding :  
```bash
sudo mkdir -p /var/lib/kubelet/config.d/ && sudo cat <<EOF | sudo tee /var/lib/kubelet/config.d/99-cri.conf
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration

containerRuntimeEndpoint: unix:///var/run/containerd/containerd.sock
cgroupDriver: systemd
EOF
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now kubelet.service
```

<details>

<summary>FOR TESTING PURPOSE : Disable authentication and authorization </summary>  

```bash
sudo mkdir -p /var/lib/kubelet/config.d && sudo cat <<EOF | sudo tee /var/lib/kubelet/config.d/70-authnz.conf
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration

authentication:
  anonymous:
    enabled: true
  webhook:
    enabled: false

authorization:
  mode: AlwaysAllow
EOF
```

Testing if the Kubelet API endpoint is accessible :

```bash
curl -k https://localhost:10250/healthz
```
</details>  

<br>

Enabling the static pods functionality :

```bash
# Create the static pod directory
sudo mkdir -p /etc/kubernetes/manifests

# Configure kubelet to monitor the static Pod directory by creating a configuration file in the kubelet drop-in directory :

cat <<EOF | sudo tee /var/lib/kubelet/config.d/50-static-pods.conf
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration

staticPodPath: /etc/kubernetes/manifests
EOF

sudo systemctl restart kubelet

```
<details>

<summary>FOR TESTING PURPOSE : Create a podinfo static pod</summary>

```bash
cat <<EOF | sudo tee /etc/kubernetes/manifests/podinfo.yaml
apiVersion: v1
kind: Pod
metadata:
  name: podinfo
spec:
  hostNetwork: true
  containers:
    - name: podinfo
      image: ghcr.io/stefanprodan/podinfo:latest
      ports:
        - containerPort: 9898
EOF
```

Testing if the static pod is running by querying the kubelet's API :
```bash
curl -sfk https://localhost:10250/pods | jq '.items[0].metadata'
```

Output :  
```json
{
  "name": "podinfo-node-01",
  "namespace": "default",
  "uid": "eeadd9f21dbe4a99e712aa25bf72161c",
  "annotations": {
    "kubernetes.io/config.hash": "eeadd9f21dbe4a99e712aa25bf72161c",
    "kubernetes.io/config.seen": "2026-05-31T15:52:48.341099561Z",
    "kubernetes.io/config.source": "file"
  }
}
```

Testing the  application running in the static pod :  
```bash
curl http://localhost:9898 | jq
```

Output :  
```json
{
  "hostname": "Node-01",
  "version": "6.12.0",
  "revision": "a547e00b6cd16bf4017852205169f29f74a86452",
  "color": "#34577c",
  "logo": "https://raw.githubusercontent.com/stefanprodan/podinfo/gh-pages/cuddle_clap.gif",
  "message": "greetings from podinfo v6.12.0",
  "goos": "linux",
  "goarch": "amd64",
  "runtime": "go1.26.3",
  "num_goroutine": "6",
  "num_cpu": "2"
}
```
</details>

<br>

---

Download and install Crictl :
```bash
CRICTL_VERSION=v1.36.0

curl -fsSLO "https://github.com/kubernetes-sigs/cri-tools/releases/download/${CRICTL_VERSION?}/crictl-${CRICTL_VERSION?}-linux-amd64.tar.gz"

sudo tar xzvof "crictl-${CRICTL_VERSION?}-linux-amd64.tar.gz" -C /usr/local/bin
```

Configure crictl to use containerd's CRI socket :
```bash
sudo cat <<EOF | sudo tee /etc/crictl.yaml
runtime-endpoint: unix:///var/run/containerd/containerd.sock
image-endpoint: unix:///var/run/containerd/containerd.sock
EOF
```

Download and install kubeletctl :  
```bash
KUBELETCTL_VERSION=v1.13

curl -fsSLO "https://github.com/cyberark/kubeletctl/releases/download/${KUBELETCTL_VERSION?}/kubeletctl_linux_amd64"

sudo install -m 755 kubeletctl_linux_amd64 /usr/local/bin/kubeletctl

```