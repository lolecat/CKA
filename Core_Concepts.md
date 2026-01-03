## 1 - Kubernetes Core Concepts

### Cluster Architecture
- **Worker Nodes** : Host applications as containers
    - Kubelet : Listens for instructions from Kube-apiserver
    - Kube-proxy : Ensures that containers can reach each others
    - Container Runtime Engine (Docker, Rkt, ContainerD, ...)
- **Master Nodes** : Manage, plan, schedule and monitor nodes
    - ETCD Cluster : key-value database storing all informations about the cluster
    - Kube-scheduler 
    - Controller-manager
        - Node-controller
        - Replication-controller
    - Kube API Server
    - Container Runtime Engine (Docker, Rkt, ContainerD, ... )

https://kubernetes.io/docs/concepts/overview/components/  
https://cloud.theodo.com/blog/control-plane-kubernetes  

---
### Containers Runtime
Kubernetes uses what's called a CRI : **Container Runtime Interface**. We can use ***crictl*** to interact with it. It's used to inspect and debug container runtimes. For debugging purposes.

Notes on Container Management :
- If using Docker : ***docker*** command
- If using ContainerD : ***nerdctl*** command
Same syntax, same options.  

But ***crictl*** acts as an universal basic container management command. It's even possible to do some basic pod management with it !

https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/  
https://blog.stephane-robert.info/docs/conteneurs/outils/crictl/

---
 ### ETCD Basics
Distributed and reliable **key-value store** running as a service listening on TCP port 2379.  
Client/Server tool, where the ***etcdctl*** command acts as a client.

in a K8s environment, it stores all the informations about the cluster, such as:
- Nodes
- Pods
- Configs
- Secrets
- Accounts
- Bindings
- Etc.

Every information got from the **Kubetcl** command comes from ETCD.

https://etcd.io/  
https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/  
https://blog.stephane-robert.info/post/kubernetes-etcd/ 

---
### Kube API Server
The Kube API Server is at the center of all the different tasks that need to be performed to request or to make a change in the cluster. 
It :
- Authenticates user
- Validates request
- Retrieves data
- Updates ETCD (ONly component that interacts directly with it)

View the kube-api-server options:
- If deployed with kumeadm: 
    > cat /etc/kubernetes/manifests/kube-apiserver.yaml
- If installed manually:
    > cat /etc/systemd/system/kube-apiserver.service
- Or by checking the process:
    > ps -aux | grep kube-api-server  
  

https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/  
https://medium.com/devops-technical-notes-and-manuals/kube-api-server-how-it-communicates-with-other-kubernetes-cluster-components-cc60b041163dle-kube-apiserver-element-central-dun-cluster-kubernetes/  
https://www.linkedin.com/pulse/demystifying-kubernetes-api-server-heart-cluster-christopher-adamson-jvf3c/  

---
### Kube Controller Manager
A process that continuously monitors the state of various components across the system, and works towards bringing the whole system to the desired functionning state.
It **watches status** and **remediates situation**.  

There are, amongst many more:
- Node controller
- Replication controller
- Deployment controller

All controllers are "packaged" in a single process, the **Kube-Controller-Manager**.

View the kube-controller-manager server options:
- If deployed with kumeadm: 
    > cat /etc/kubernetes/manifests/kube-controller-manager.yaml
- If installed manually:
    > cat /etc/systemd/system/kube-controller-manager.service
- Or by checking the process:
    > ps -aux | grep kube-controller-manager

https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/  
https://medium.com/@nuwanwe/understanding-the-kubernetes-controller-manager-b34db5b92dd4  

---
### Kube Scheduler

View the kube-scheduler options:
- If deployed with kumeadm: 
    > cat /etc/kubernetes/manifests/kube-scheduler.yaml
- If installed manually:
    > cat /etc/systemd/system/kube-scheduler.service
- Or by checking the process:
    > ps -aux | grep kube-scheduler

https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/  
https://devopssec.fr/article/comprendre-manipuler-scheduler-kubernetes  

---
### Kubelet

Always must be installed manualy on worker nodes. It's the component that registers a worker node in the K8s cluster. It's also in charge of communication with the container engine on the node, and monitoring node and pods. 

So, in summary, it:
- Registers the node
- Create pods
- Monitors node and pods

Checking the Kubelet process:
> ps -aux | grep kubelet  



---
### Kube Proxy



https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/  
https://medium.com/@amroessameldin/kube-proxy-what-is-it-and-how-it-works-6def85d9bc8f

---
### Pods

---
### Services

Different types of services:
- NodePort
- ClusterIP
- LoadBalancer

Port range for NodePorts: 30000 to 32767

---
### Namespaces

