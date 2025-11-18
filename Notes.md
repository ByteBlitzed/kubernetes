1. Kubernetes is an Orchestration tool.
# Orchestration means automatically managing, coordinating, and controlling multiple containers so they run smoothly together.

# Orchestration = automating the deployment, Scaling containers, Restarting crashed containers,Load balancing, Service discovery, networking, and management of containers.

K8s Architecture:

k8s has two main parts:
1. Maste node: (Controls, manages, schedules everything).
2. Worker nodes: (Actually run your applications/containers).


# Master node contains the components that manage the cluster.

1. API Server: (gatekeeper of Kubernetes)
-> Entry point for all commands
-> Every **kubectl command** goes to API Server
-> Validates requests and updates the cluster state

2. etcd (Distributed Database)
-> Stores all cluster data (config, secrets, state)
-> Highly available key-value store.

3. Scheduler: (resource allocator)
-> Decides which worker node will run a newly created Pod
-> Based on:
    resources available
    taints/tolerations
    affinity/anti-affinity
    load

4. Controller Manager: Contains controllers that continuously check and maintain desired state.
Important controllers inside it::

## Node Controller: Checks node health, removes pods from dead nodes.

## Replication Controller: Ensures the required number of pods are always running.

## Deployment Controller: Manages rolling updates, rollbacks.

## Service Account & Token Controller: Manages access permissions


# Woker nodes (where Application/container runs)
Woker nodes run the actual workloads: your containers, apps, microservies.

1. kubelet
-> Agent that runs on every worker node.
-> Talks to API server.
-> Ensure containers are runing in Pods.
-> Execute instruction given by Master node.

2. kube-proxy (service proxy): network traffic controller.
-> Manages networking rules on nodes.
-> Enable communication
    Pod <-> Pod
    Pod <-> Service
    outside world <-> service

-> uses iptables / IPVS rules

## To access Pods : Outside User → Service (ClusterIP / NodePort / LoadBalancer) → Pod

3. Container Runtime: (Like Docker, containerd, CRI-O)
-> runs the actual container inside Pod.
->Manages by kublete.

# What are Pod (Smallest Deployable Unit):

## Kubernetes never deals with a container directly.

A Pod is a wrapper around one or more container.

-> A Pod may contain one container or many tightly-coupled containers.
-> All containers inside a Pod share:
    Same IP address.
    Same network namespace.
    Same storage volume
## Kubernetes schedule Pods, not containers.

Node contains multiple Pods, each Pods wraps one or more containers.


# Overall Hierarchy:
Cluster
 ├── Nodes (Master + Workers)
 │     ├── Worker Node
 │     │     ├── Pods
 │     │     │     ├── Containers
 │     │     └── kubelet + kube-proxy + runtime
 │     └── Master Node
 │           └── Control Plane (API Server, Scheduler, Controller Manager, etcd)
 ├── Services
 │     └── Manage & expose Pods


# Container Network Interface (CNI): is a standard that k8s uses to manages networking for pods.

When k8s create a Pod, it ask CNI plugin to:
1. Assign IP address: every pod gets a unique IP inside the cluster.
2. Configure Pod n/w interface
3. set routing rules


# There are multiple methods to create Kubernetes Cluster:
1. Kubeadm : To run n nodes in a cluster using kubeadm, you need to create n aws instance.
2. Minikube 
3. KIND Cluster : Kubernetes-IN-Docker
4. EKS/AKS/GKE

# Creating KIND Cluster:
1. install KIND.
2. create config.yml
<!-- 
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

nodes:
- role: control-plane
  image: kindest/node:v1.31.2

- role: worker
  image: kindest/node:v1.31.2

- role: worker
  image: kindest/node:v1.31.2

- role: worker
  image: kindest/node:v1.31.2
  extraPortMappings:
    - containerPort: 80
      hostPort: 80
      protocol: TCP
    - containerPort: 443
      hostPort: 443
      protocol: TCP
 -->
node 1 : control-plane
node 2, 3, 4: workers 
node 4: has extra port mapping. (only one node can bind to a host port (80, 443) at a time)

3. run cmd: $ kind create cluster --name=tws-cluster --config=config.yml

# Creating cluster using minikube:
1. Start Docker Desktop.
2. Run PowerShell as Administrator and execute: minikube start --driver=docker (to run on local)
3. kubectl get nodes by default points to minikube (if exist).

# To switch from KIND to minikube: 
$ kubectl config use-context minikube
General: $ kubectl config use-context minikube 

$ kubectl config use-context kind-tws-cluster 
General: $ kubectl config use-context kind-<cluster-name> 


container(s) runs inside Pods, now for autoscaling and auto healing we need Deployment, for outside world to access it we need to provide it as a service.

containers -> Pods -> Deployment -> Service.

-> Multiple services are running on the same cluster. 
-> There must be a defined distinguised inside cluster between the services.

# Namespace: is a logical partition inside a k8s cluster that helps you organize resource and prevent name conflicts.
Need of Namespace:
1. Avoid resource name conflicts: Two Deployments with the same name cannot exist in the same namespace, but can exist in different namespace.
2. Better Organization: Namespace help divide cluster for different teams/env.
3. Can allow Role Base Access Control (RBAC)
4. Resource Quotas: can give limit per namespace, dev gets 4GB  + 2CPUs and prod get 20GB + 8CPUs.


## Namespaces share the same nodes, same cluster network, same storage

## Namespace in a k8s cluster do NOT share the same IP (Namspace do not have IP), only pod, Service and Node have IPs

Cluster Network (one network)
 ├── Namespace dev
 │     └── Pods (unique IPs) 
 ├── Namespace prod
 │     └── Pods (unique IPs)
 └── Namespace test
       └── Pods (unique IPs)

all container inside a Pod share same IP.


$ kubectl get ns\
$ kubectl get pods
$ kubectl get pods -n <namespace-name>

To create namespace : $ kubectl create ns <namespace-name>
To create pod: $ kubectl run nginx --image=nginx
Since we don't specify the namespace in which this pod must run It by default run in default.

$ kubectl run <pod-name> --image=<image-name>


To delete pod: $ kubectl delete pod <pod-name>
kubectl delete pod nginx