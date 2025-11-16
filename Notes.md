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




