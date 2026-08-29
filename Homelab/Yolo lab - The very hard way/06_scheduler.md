> #### To-Do :
> - [ ] Clean up and format this doc
> - [ ] Add some details and explanations
> - [ ] Add a "summary script" at the end, to one shot all the steps 

---

Versions used :
- kube-scheduler : [v1.36.2](https://dl.k8s.io/v1.36.2/bin/linux/amd64/kube-scheduler)
 
---

Download and install kube-scheduler :
```bash
KUBE_VERSION=v1.36.2

curl -fsSLO "https://dl.k8s.io/${KUBE_VERSION?}/bin/linux/amd64/kube-scheduler"

sudo install -m 755 kube-scheduler /usr/local/bin
```

Download the systemd unit file for kube scheduler :
```bash
cat <<EOF | sudo tee /etc/systemd/system/kube-scheduler.service
[Unit]
Description=Kubernetes Scheduler
Documentation=https://kubernetes.io
After=kube-apiserver.service
Wants=kube-apiserver.service

[Service]
ExecStart=/usr/local/bin/kube-scheduler --kubeconfig=/etc/kubernetes/scheduler.conf

Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF
```

Generate a certificate and key for kube-scheduler :
```bash
cd /etc/kubernetes/pki

sudo openssl genrsa -out scheduler.key 2048
sudo openssl req -new -key scheduler.key -out scheduler.csr -subj "/CN=system:kube-scheduler"
sudo openssl x509 -req -in scheduler.csr -out scheduler.crt -CA ca.crt -CAkey ca.key -days 365
```

Generate the scheduler.conf kubeconfig file :
```bash
sudo kubectl config set-cluster default \
    --kubeconfig=/etc/kubernetes/scheduler.conf \
    --certificate-authority=/etc/kubernetes/pki/ca.crt \
    --embed-certs=true \
    --server=https://127.0.0.1:6443

sudo kubectl config set-credentials default \
    --kubeconfig=/etc/kubernetes/scheduler.conf \
    --client-certificate=/etc/kubernetes/pki/scheduler.crt \
    --client-key=/etc/kubernetes/pki/scheduler.key \
    --embed-certs=true

sudo kubectl config set-context default \
    --kubeconfig=/etc/kubernetes/scheduler.conf \
    --cluster=default \
    --user=default

sudo kubectl config use-context default \
    --kubeconfig=/etc/kubernetes/scheduler.conf
```

Start the scheduler service :
```
sudo systemctl daemon-reload
sudo systemctl enable --now kube-scheduler
```