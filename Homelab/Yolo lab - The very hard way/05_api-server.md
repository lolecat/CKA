> #### To-Do :
> - [ ] Clean up and format this doc
> - [ ] Add some details and explanations
> - [ ] Add  the TLS part : CA creation, apiserver + admin certs, apiserver service unit update, kubeconfig
> - [ ] Add a "summary script" at the end, to one shot all the steps 

---

Versions used : 
- kube-apiserver : [v1.36.2](https://dl.k8s.io/v1.36.2/bin/linux/amd64/kube-apiserver)  
- kubectl : [v1.36.2](https://dl.k8s.io/v1.36.2/bin/linux/amd64/kubectl)

---

Download and install kube-apiserver :
```bash
KUBE_VERSION=v1.36.2

curl -fsSLO "https://dl.k8s.io/${KUBE_VERSION?}/bin/linux/amd64/kube-apiserver"

sudo install -m 755 kube-apiserver /usr/local/bin
```

Create a directory for kube-apiserver certificates and generate the service account keys that kube-apiserver will use to sign service account tokens :
```bash
sudo mkdir -p /etc/kubernetes/pki
cd /etc/kubernetes/pki

sudo openssl genrsa -out sa.key 2048
sudo openssl rsa -in sa.key -pubout -out sa.pub
```
Then configure the systemd unit file and add the necessary command-line flags :
```bash
cat <<EOF | sudo tee /etc/systemd/system/kube-apiserver.service
[Unit]
Description=Kubernetes API Server
Documentation=https://kubernetes.io
After=etcd.service
Requires=etcd.service

[Service]
Type=notify

ExecStart=/usr/local/bin/kube-apiserver \
    --service-cluster-ip-range=10.96.0.0/12 \
    --service-account-issuer=https://kubernetes.default.svc.cluster.local \
    --service-account-key-file=/etc/kubernetes/pki/sa.pub \
    --service-account-signing-key-file=/etc/kubernetes/pki/sa.key \
    --etcd-cafile=/etc/etcd/pki/ca.crt \
    --etcd-certfile=/etc/etcd/pki/client.crt \
    --etcd-keyfile=/etc/etcd/pki/client.key \
    --etcd-servers=https://127.0.0.1:2379 \
    --authorization-mode=Node,RBAC

EnvironmentFile=-/etc/default/%p

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

---

FOR TESTING PURPOSES : Enable and use static-based authentication

```bash
echo "louis,admin,admin,system:masters" | sudo tee /etc/kubernetes/tokens.csv
```

Add the folowing lines to the kube-apiserver service file :
```
    --anonymous-auth=false \
    --token-auth-file=/etc/kubernetes/tokens.csv
```

Reload the systemd daemon and restart the kube-apiserver service, then test the token auth :
```bash
sudo systemctl daemon-reload
sudo systemctl restart kube-apiserver

curl -f -k -H "Authorization: Bearer louis" https://localhost:6443/api/v1/namespaces
```

---

Download and install kubectl :
```bash
KUBE_VERSION=v1.36.2

curl -fsSLO "https://dl.k8s.io/${KUBE_VERSION?}/bin/linux/amd64/kubectl"

sudo install -m 755 kubectl /usr/local/bin

kubectl completion bash | sudo tee /etc/bash_completion.d/kubectl
```


