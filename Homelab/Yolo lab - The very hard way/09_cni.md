> #### To-Do :
> - [ ] Clean up and format this doc
> - [ ] Add some details and explanations
> - [ ] Add a "summary script" at the end, to one shot all the steps 

---

### Install Cilium

On the Master node :
```bash
# Install Helm and add the Cilium repo
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh

helm repo add cilium https://helm.cilium.io/
```

Since the cluster has been configured "The very hard way", some changes need to be done in the kube-apiserver systemd unit-file :
```bash
# vi /etc/systemd/system/kube-apiserver.service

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
        --anonymous-auth=false \
        --allow-privileged=true \           # <-- Add this line
        --token-auth-file=/etc/kubernetes/tokens.csv \
        --authorization-mode=Node,RBAC \
        --tls-cert-file=/etc/kubernetes/pki/apiserver.crt \
        --tls-private-key-file=/etc/kubernetes/pki/apiserver.key \
        --client-ca-file=/etc/kubernetes/pki/ca.crt \
        --kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt \
        --kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key \
        --enable-bootstrap-token-auth=true

EnvironmentFile=-/etc/default/%p

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Then, restart the service :
```bash
sudo systemctl daemon-reload
sudo systemctl restart kube-apiserver
```

And install Cilium :
```bash
helm install cilium cilium/cilium --version 1.20.2 --namespace kube-system \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=192.168.33.11 \
  --set k8sServicePort=6443 \
  --set operator.replicas=1 \
  --set ipam.operator.clusterPoolIPv4PodCIDRList=10.244.0.0/16
```
VERIFY :
```
kubectl get all -A

NAMESPACE     NAME                                   READY   STATUS 
kube-system   pod/cilium-2sd8l                       1/1     Running
kube-system   pod/cilium-envoy-qk6kq                 1/1     Running
kube-system   pod/cilium-envoy-trm8w                 1/1     Running
kube-system   pod/cilium-g5v2g                       1/1     Running
kube-system   pod/cilium-operator-74b77c5fb9-6p229   1/1     Running

NAMESPACE     NAME                   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)  
default       service/kubernetes     ClusterIP   10.96.0.1       <none>        443/TCP  
kube-system   service/cilium-envoy   ClusterIP   None            <none>        9964/TCP 
kube-system   service/hubble-peer    ClusterIP   10.102.172.44   <none>        443/TCP  

NAMESPACE     NAME                          DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR          
kube-system   daemonset.apps/cilium         2         2         2       2            2           kubernetes.io/os=linux 
kube-system   daemonset.apps/cilium-envoy   2         2         2       2            2           kubernetes.io/os=linux 

NAMESPACE     NAME                              READY   UP-TO-DATE   AVAILABLE 
kube-system   deployment.apps/cilium-operator   1/1     1            1         

NAMESPACE     NAME                                         DESIRED   CURRENT   READY 
kube-system   replicaset.apps/cilium-operator-74b77c5fb9   1         1         1     
```


TESTS :
```
kubectl run pod-a --image=busybox --overrides='{"spec":{"nodeName":"node-01"}}' -- sleep 3600
kubectl run pod-b --image=busybox --overrides='{"spec":{"nodeName":"node-02"}}' -- sleep 3600

kubectl get pods -o wide

NAME    READY   STATUS    RESTARTS   AGE   IP             NODE      NOMINATED NODE   READINESS GATES
pod-a   1/1     Running   0          17s   10.244.0.182   node-01   <none>           <none>
pod-b   1/1     Running   0          9s    10.244.1.233   node-02   <none>           <none>

kubectl exec pod-a -- ping -c3 10.244.1.233

PING 10.244.1.233 (10.244.1.233): 56 data bytes
64 bytes from 10.244.1.233: seq=0 ttl=63 time=0.709 ms
64 bytes from 10.244.1.233: seq=1 ttl=63 time=0.434 ms
64 bytes from 10.244.1.233: seq=2 ttl=63 time=0.520 ms

--- 10.244.1.233 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 0.434/0.554/0.709 ms

```

Enable Hubble UI :
```
helm upgrade cilium cilium/cilium --version 1.20.2 \
   --namespace kube-system \
   --reuse-values \
   --set hubble.relay.enabled=true \
   --set hubble.ui.enabled=true
```

Install GatewayAPI CRDs :
```bash
GWAPI_VERSION=1.6.3

kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v${GWAPI_VERSION}/config/crd/standard/gateway.networking.k8s.io_gatewayclasses.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v${GWAPI_VERSION}/config/crd/standard/gateway.networking.k8s.io_gateways.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v${GWAPI_VERSION}/config/crd/standard/gateway.networking.k8s.io_httproutes.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v${GWAPI_VERSION}/config/crd/standard/gateway.networking.k8s.io_referencegrants.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v${GWAPI_VERSION}/config/crd/standard/gateway.networking.k8s.io_grpcroutes.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v${GWAPI_VERSION}/config/crd/standard/gateway.networking.k8s.io_backendtlspolicies.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v${GWAPI_VERSION}/config/crd/standard/gateway.networking.k8s.io_tlsroutes.yaml
```

Enable GatewayAPI support :
```bash
helm upgrade cilium cilium/cilium --version 1.20.2 \
   --namespace kube-system \
   --reuse-values \
   --set gatewayAPI.enabled=true

kubectl -n kube-system rollout restart deployment/cilium-operator
kubectl -n kube-system rollout restart ds/cilium
```

Enable L2 Discovery support :
```bash
helm upgrade cilium cilium/cilium --version 1.20.2 \
   --namespace kube-system \
   --reuse-values \
   --set l2announcements.enabled=true

kubectl -n kube-system rollout restart deployment/cilium-operator
kubectl -n kube-system rollout restart ds/cilium
```

