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

```bash
sudo mkdir -p /etc/kubernetes/pki
sudo cp /home/louis/ca.crt /etc/kubernetes/pki/
```


