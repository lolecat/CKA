> #### To-Do :
> - [ ] Clean up and format this doc
> - [ ] Add some details and explanations
> - [ ] Add a "summary script" at the end, to one shot all the steps 

---

> The following commands need to run on the master node

Before a worker node can join the cluster, the control plane needs a few things configured :
- A client certificate so kube-apiserver can talk back to kubelets
- Bootstrap token authentication so new kubelets can authenticate with a temporary token
- RBAC rules so bootstrap tokens have permission to request certificates

Generate the master node client's certificate to communicate with the worker node's kubelet :
```bash
cd /etc/kubernetes/pki

sudo openssl genrsa -out apiserver-kubelet-client.key 2048
sudo openssl req -new -key apiserver-kubelet-client.key -out apiserver-kubelet-client.csr -subj "/CN=kube-apiserver-kubelet-client/O=system:masters"

sudo openssl x509 -req \
    -in apiserver-kubelet-client.csr \
    -out apiserver-kubelet-client.crt \
    -CA ca.crt -CAkey ca.key \
    -days 365
```

Add the following flags to the kube-apiserver.service unit file :
```bash
# sudo vi /etc/systemd/system/kube-apiserver.service

# ...
ExecStart=/usr/local/bin/kube-apiserver \
    # ...
    --kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt \
    --kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key \
    --enable-bootstrap-token-auth=true

# ...
```

Then restart the service :
```bash
sudo systemctl daemon-reload
sudo systemctl restart kube-apiserver
```

Generate a secret containing the bootsrap token :
```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: bootstrap-token-abcdef
  namespace: kube-system

# Special type for bootstrap tokens
type: bootstrap.kubernetes.io/token

stringData:
  token-id: abcdef
  token-secret: 0123456789abcdef

  usage-bootstrap-authentication: "true"
EOF
```

The bootstrap token authenticates the kubelet as a member of the system:bootstrappers group. By default, this group has no permissions to do anything, so it's necessary to grant it the correct permissions.

1. Access to initiate the TLS bootstrap process :
```bash
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kubelet-bootstrap
subjects:
  - kind: Group
    name: system:bootstrappers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: system:node-bootstrapper
  apiGroup: rbac.authorization.k8s.io
EOF
```

2. Configure automatic approval using a CertificateSigningRequest controller :
```bash
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-autoapprove-bootstrap
subjects:
  - kind: Group
    name: system:bootstrappers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: system:certificates.k8s.io:certificatesigningrequests:nodeclient
  apiGroup: rbac.authorization.k8s.io
EOF
```
3. Grant nodes the ability to rotate their own certificates :
```bash
kubectl apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: node-autoapprove-certificate-rotation
subjects:
  - kind: Group
    name: system:nodes
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: system:certificates.k8s.io:certificatesigningrequests:selfnodeclient
  apiGroup: rbac.authorization.k8s.io
EOF
```

<br>


| **ClusterRoleBinding**  | **ClusterRole** | **Group** | **Purpose**  |
|---|---|---|---|
| kubelet-bootstrap | system:node-bootstrapper | system:bootstrappers | Allows creating CSRs |
| node-autoapprove-bootstrap | system:certificates.k8s.io:certificatesigningrequests:nodeclient | system:bootstrappers | Auto-approves initial node CSRs |
| node-autoapprove-certificate-rotation | system:certificates.k8s.io:certificatesigningrequests:selfnodeclient | system:nodes | Auto-approves certificate renewals |

<br>

---
Copy the CA certificate file to the worker node :
```bash
cd /etc/kubernetes/pki
sudo scp ca.crt louis@192.168.33.12:/home/louis/ca.crt
```

> The following commands need to run on the worker node

Move the copied CA cert file to /etc/kubernetes/pki directory
```bash
sudo mkdir -p /etc/kubernetes/pki
sudo cp /home/louis/ca.crt /etc/kubernetes/pki/
```

Update the kubelet configuration to require authentication :
```bash
cat <<EOF | sudo tee /var/lib/kubelet/config.d/70-authnz.conf
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration

authentication:
  anonymous:
    enabled: false
  webhook:
    enabled: false
  x509:
    clientCAFile: /etc/kubernetes/pki/ca.crt

authorization:
  mode: AlwaysAllow
EOF
```

Create the bootstrap kubeconfig :
```bash
sudo kubectl config set-cluster default \
    --kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf \
    --certificate-authority=/etc/kubernetes/pki/ca.crt \
    --embed-certs=true \
    --server=https://192.168.33.11:6443

sudo kubectl config set-credentials default \
    --kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf \
    --token=abcdef.0123456789abcdef

sudo kubectl config set-context default \
    --kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf \
    --cluster=default \
    --user=default

sudo kubectl config use-context default \
    --kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf
```

Update the kubelet service unit file :
```bash
cat <<EOF | sudo tee /etc/systemd/system/kubelet.service
[Unit]
Description=Kubernetes Kubelet
Documentation=https://kubernetes.io
After=containerd.service
Requires=containerd.service

[Service]
Type=notify

ExecStart=/usr/local/bin/kubelet \
  --config-dir=/var/lib/kubelet/config.d/ \
  --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf \
  --kubeconfig=/etc/kubernetes/kubelet.conf

ExecStartPre=-/bin/mkdir -p /var/lib/kubelet/config.d/

Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF
```

Restart the kubelet service :
```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

<br>

---

Command to display the node CSR's content :
```bash
kubectl get csr <node-csr-name> --output jsonpath="{.spec.request}" | base64 -d | openssl req -noout -text
```
Output :
```
Certificate Request:
    Data:
        Version: 1 (0x0)
        Subject: O = system:nodes, CN = system:node:node-01
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
                    04:f0:43:f2:91:0c:b3:bf:df:af:81:67:4e:98:c0:
                    d5:a2:15:4f:44:51:18:bf:6c:5c:8f:8d:89:5a:7f:
                    f3:e6:64:9f:1a:7a:0d:b2:7d:0f:95:91:91:70:66:
                    2a:5f:52:35:a2:30:03:6d:65:6e:5d:d5:9b:5d:69:
                    4f:33:72:71:bf
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        Attributes:
            (none)
            Requested Extensions:
    Signature Algorithm: ecdsa-with-SHA256
    Signature Value:
        30:45:02:20:53:f7:23:22:0b:67:5f:ad:18:bb:54:b3:18:d8:
        d1:8f:e8:03:e4:4c:47:b5:f3:21:4f:d5:87:00:01:a4:04:45:
        02:21:00:ae:41:96:40:75:c8:73:df:41:79:ce:6a:61:d6:9d:
        b9:b5:fd:0b:9c:64:db:f3:5c:46:2e:62:a9:0a:43:41:e9
```

Note that my node's hostname is "Node-01", but the subject sent in the CSR is "node-01" : kubelet automatically converts hostnames in lowercase in order to respect the kubernetes naming convention.