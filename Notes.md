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
-> Each pod has its own isolated volumes.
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
1. Kubeadm : To run nodes in a cluster using kubeadm, you need to create an aws instance.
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

$ kubectl get ns
$ kubectl get pods
$ kubectl get pods -n <namespace-name> 

To create namespace: 
$ kubectl create ns <namespace-name>

To delete namespace:
$ kubectl delete ns <namespace-name>


To create pod: 
$ kubectl run <pod-name> --image=<image-name>
$ kubectl run nginx --image=nginx
Since we don't specify the namespace in which this pod must run It by default run in default.

To delete pod: 
$ kubectl delete pod <pod-name> -n <namespace>
$ kubectl delete pod nginx
$ kubectl delete pods nginx -n nginx

# $ kubectl delete -f pod.yml


To run pod in a specific namespace:
$ kubectl run <pod-name> --image=<image-name> -n <namespace>
$ kubectl run nginx --image=nginx -n nginx

# Using manifest file to config namespace, pods , deploy and service.
create namespace.yml, then run:
$ kubectl apply -f namespace.yml

# There are two ways to create namespace:
1. run command : $ kubectl create ns <namespace-name>

2. create manifest file (namespace.yml) and run : $ kubectl apply -f namespace.yml

# There are two ways to create pod:
1. run command: $kubectl run <pod-name> --image=<image-name> -n <namespace-name>
2. create manifest file(pod.yml), then run: kubectl apply -f pod.yml


# $ kubectl exec -it pod/nginx-pod -n nginx -- bash
This command opens an interactive Bash shell inside the pod named nginx-pod located in the nginx namespace.

# $ kubectl describe pod/nginx-pod -n nginx:
This command shows a detailed explanation and event history of the pod named nginx-pod inside the nginx namespace.

To scale the pod we need deployment.

Need of Deployment:  
A Pod is the smallest unit in Kubernetes, but Pods are NOT reliable:

If a pod crashes → it does not restart automatically
If a node fails → pod is lost forever
If you want more replicas → you must create pods manually
If you want to update an image → you must delete and recreate pods manually

Deployment solves all these problems
1. Auto restart and healing: If a pod dies, Deployment recreates it automatically.
2. Scaling (create multiple replicas)
3. Rolling updates (update version with 0 downtime)
4. Rolling support: If an update breaks the app, Deployment returns to last stable version.

1. Replication Controller (RC): (Deprecated Method)
-> Method of ensuring a fixed number of pods are running. 
-> If a pod crashes -> RC creates a new one

2. ReplicaSet (RS):
Improved version of Replication Controller, Used interally by Deployment

-> Ensure desired number of pods.
-> Supports set-based selectors

Cannot do: Rolling update, Rollback, History tracking.

3. Deployment: 
-> Create and manage ReplicaSet
-> Support rolling updates
-> Support downtime
-> Maintains pod version history
-> Ensure desired number of replicas
-> Used for stateless Application.

4. Stateful Set.
Used when app required stable, persistent identity per pod.

A pod in a StatefulSet has a fixed identity that never changes, even if the pod is deleted, rescheduled, or recreated such as

-> stable pod names (provided by Stateful Set)
-> stable Network identity (DNS): Even if the pod moves to another node, the DNS name stays the same

-> Provides stable persistent storage (Persistent storage means storage that survives even after the Pod dies)
-> Ensure ordered:
  Pod creation
  Pod deletion
  Pod updates

Use case example:
1. Database
2. Kafka
3. Zookeeper
4. Redis Cluster
5. MongoDB ReplicaSet.

# Explaination deployment.yml:
1. label: label is added to each Pod created by this Deployment.
Purpose of Label:
-> Identify pods
-> Help selector find the right pods

2. selector: It tells deployment which pods it should manage.
-> our deployment owns all Pods that have label app=nginx.

3. template: blueprint of pods that the deployment will create

Deployment
   |
   |-- selector: app=nginx
   |
ReplicaSet
   |
   |-- creates pods using template
   |
Pods
   |
   |-- labels: app=nginx

# $ kubectl apply -f deployment.yml : To create deployment 
# $ kubectl get deployment -n nginx: list all the deployment in namespace.

# $ kubectl scale deployment/nginx-deployment -n nginx --replicas=5 
This cmd scale the deployment named nginx-deployment in the nginx namespace to 5 pods.

We always start with replica = 1.

* $ kubectl get pods -n nginx -o wide: It give more info about pods.

# How to Rolling update:
* changin the version of nginx(image):

$ kubectl set image deployment/nginx-deployment -n nginx nginx=nginx:1.28.0

kubernetes performs a rolling update.
1. New pods (with new image) are created first
2. Old pods keep running during this time
3. Once new pods become ready -> old pods are terminated.

# Replicaset
create replicaset.yml same as deployment.yml, just change the kind, name.

$ kubectl apply -f replicaset.yml
$ kubectl get replicaset -n nginx

# DaemonSet: ensure each worker node is running atleast one pod.
daemonset.yml mai replica key-value pair nhi hota.

$ kubectl apply -f daemonset.yml
$ kubectl delete -f daemonset.yml

# Job: Job is used for **tasks** that must run once, finish and stop

Job can run:
1. Single threaded (one pod at a time)
2. Parallel (multiple pods at the same time)

A Job guarantess:
-> The pod run until it completes
-> If it fails -> k8s retries
-> Once completed pod doesnot restart. 

# create job.yml
1. $ kubectl apply -f job.yml
2. $ kubectl get job -n nginx : shows the job name only.
3. $ kubectl get pods -n nginx -l job-name=demo-job : shows the pod created by that job.
4. $ kubectl logs pod/demo-job-s56zl -n nginx: show the log (output) of the job.

-> demo-job-s56zl: this is the pod name created by demo-job.

# Cron Job:
A CronJob in K8s is a Job that runs on a schedule.
CronJob = scheduling mechanism + repeated Jobs

To create schedule: https://crontab.guru/

NODE (host machine)
|
|-- /data          (physical folder)
|-- /backups       (physical folder)
      ↑
      | mount
      ↓
CONTAINER (backup-container)
|
|-- /data          (mounted view of node:/data)
|-- /backups       (mounted view of node:/backups)

# Storage:
## Persistent Volume:
A container can store data internally, but that data is temporary.
To persist data across restarts, a container must mount external storage using volumes.


A Pod runs on a node (physical or virtual machine) and can be terminated or recreated at any time.
Since a Pod’s filesystem is ephemeral, any data stored inside it is lost when the Pod is deleted.

To preserve data beyond the lifecycle of a Pod, Kubernetes uses Persistent Volumes (PV) to provide storage from the underlying host or external system, and Persistent Volume Claims (PVC) to request and attach that storage to Pods.

$ kubectl apply -f persistentVolume.yml: It creates persistent volume in the host machine.
$ kubectl get pv : to list all the persistent volume.

# To claim Persistent Volume:

$ kubectl apply -f persistentVolumeClaim.yml
$ kubectl get pvc

# creating a deployment with persistent storage container:
<!-- 
volumeMounts:
        - mountPath: /var/www/html # path inside the container mounted with the my-volume
          name: my-volume
 -->
Mount this volume 'my-volume' inside the container at path /var/www/html
Any data container write to /var/www/html actually goes to PV (/mnt/data).

<!-- 
volumes:
      - name: my-volume
        persistentVolumeClaim:
          claimName: local-pvc # reference to the persistent volume claim (1gb claim)
 -->

connect 'my-volume' with pvc

Scenario:
1. mounted a PVC-backed volume at:
Container path: /var/www/html
2. PV backend directory on the worker node/ physical system is:
Node path: mnt/data

Anything you write inside pod at /var/www/html will be stored physically on the worker node at /mnt/data

$ kubectl get pods -n nginx -o wide
NAME                                READY   STATUS    RESTARTS   AGE    IP           NODE                  NOMINATED NODE   READINESS GATES
nginx-deployment-6f59995b97-fhd5m   1/1     Running   0          5h2m   10.244.2.3   tws-cluster-worker2   <none>           <none>
nginx-deployment-6f59995b97-rnv6c   1/1     Running   0          5h2m   10.244.3.2   tws-cluster-worker3   <none>           <none>

pods are running on worker 2 and worker 3

proof:
$ docker ps
CONTAINER ID   IMAGE                  COMMAND                  CREATED       STATUS       PORTS                                      NAMES
c3b66ed3937d   kindest/node:v1.31.2   "/usr/local/bin/entr…"   3 weeks ago   Up 7 hours   127.0.0.1:55221->6443/tcp                  tws-cluster-control-plane     
a8c02971d81b   kindest/node:v1.31.2   "/usr/local/bin/entr…"   3 weeks ago   Up 7 hours                                              tws-cluster-worker2
0962aa3f42eb   kindest/node:v1.31.2   "/usr/local/bin/entr…"   3 weeks ago   Up 7 hours   0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   tws-cluster-worker3
999fa12c25b6   kindest/node:v1.31.2   "/usr/local/bin/entr…"   3 weeks ago   Up 7 hours                                              tws-cluster-worker

use container ID of worker 2 to enter inside the worker2
$ docker exec -it a8c02971d81b
$ docker exec -it <container-id>

# To delete pv and pvc:
$ kubectl delete pv/<pv-name>
$ kubectl delete pvc/<pvc-name>

# Service:
is needed to expose the pod to the outer world.
-> run service then port forward (because this cluster is a docker container).

## Small Project (django-notes-app)
### Steps:
1. Clone the project
2. Build Docker image from Dockerfile
$ docker build -t <image-name: tag> <build-context>

3. Tag and push image to Docker Hub
Tagging is compulsory if you want to push to Docker Hub. You cannot push an untagged local image.
Docker Hub expects an image in this format:
<dockerhub-username>/<repo-name>:<tag>

$ docker image tag notes-app-k8s:latest rajat1229/notes-app-k8s:latest
It just creates a new reference pointing to the same image layers. 
No duplication → Same image, two names.

$ docker push rajat1229/notes-app-k8s:latest

4. Create namespace
5. Create deployment using that image
6. Kubernetes pulls the image from Docker Hub and runs pods
7. Create service to expose it
8. Port-forward (or ingress) to access app

# What is Ingress:
Ingress is the main gate of your kubernetes cluster for external traffic
It decides:
1. Which URL should go to which service (One IP, many paths using routing of service)
2. Who is allowed to enter

Curx: traffing rerouting

Ingress Controller is needed for routing at cluster level

We need to expose ingress-controller which was installed on kind cluster
Expose : ingress-nginx-controller

# Resource Quotas: is a limit that you set on a namespace to control how much:
CPU, Memory, Storage, Number of pods/service/PVC a team or application is allowed to use.

Resource Quotas prevents resource hogging.

$ kubectl describe pod/<pod-name> -n <namespace>

# Probes: are health checks that Kubernetes performs on your containers.
1. liveness probe: Checks whether the container is still running properly, not stuck or dead.
If liveness probe fails: Kubernetes kills the container and restarts it.
2. readiness probe: Checks whether the app is ready to serve users.
3. startup probe: Used for apps that take a long time to start.
