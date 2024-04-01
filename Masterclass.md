# Containers

Containers have become the de facto **compute units** of modern cloud-native applications.

* Containers are the third computing model, after bare metal and virtual machines - and containers are here to stay. Unlike a VM, which provides hardware virtualization, a container provides operating-system-level virtualization by abstracting the "user space," not the entire operating system. The operating system-level architecture is being shared across containers. It's what makes containers so lightweight.

* Containers are often referred to as “lightweight” because they share the machine’s OS kernel. Containers are unix processes, not lightweight VMs, a container provides operating-system-level virtualization by abstracting the "user space"

* We don't put `ssh, curl, wget` into containers we just put the app and its dependencies.

## Containers events and history:

* 2015: Docker [donated](https://www.docker.com/blog/runc/) its core container runtime engine [runC](https://github.com/opencontainers/runc) to [OCI](https://opencontainers.org/about/overview/) as a reference implementation

* 2017: Docker [donated](https://thenewstack.io/docker-donate-container-runtime-containerd-cloud-native-computing-foundation/) its core container runtime [containerd](https://containerd.io/) to CNCF

* From container to pod — [demystifying container runtimes](https://medium.com/faun/from-container-to-pod-demystifying-container-runtimes-a3fd03ee0601), also nice history of containerd [here](https://www.docker.com/blog/containerd-vs-docker/)


## Containers 101:
* Historically, the first containers just provided isolation of the root file system (via chroot), with FreeBSD jails extending this to additional namespaces such as process IDs.

* `chroot` = **system call** was introduced during the development of [Version 7 Unix](https://en.wikipedia.org/wiki/Version_7_Unix) in 1979. chroot command changes the apparent root directory of the current process as well as its child processes, tutorial [here](https://www.youtube.com/watch?v=ITgWN0oGlzk)

* [VServer](http://linux-vserver.org/Welcome_to_Linux-VServer.org) = separate the user-space environment into distinct units (Virtual Private Servers) in such a way that each VPS looks and feels like a real server to the processes contained within, as they run on the same kernel.

* Linux Namespaces = Kernel can place specific system resources inside a namespace and ensures that processes that are members of that namespace can see resources like files, Process Id list, network interfaces, mount points, and hostname. Each container is added to a specific set of namespaces, which are only used by that container.

* Linux Control Groups ([cgroups](https://man7.org/linux/man-pages/man7/cgroups.7.html)) = limits the amount of resources the process can consume (CPU, memory). Control groups partition sets of processes and their children into groups in order to manage and limit the resources they consume. Control groups place restrictions on the amount of system resources the processes belonging to a specific container might use. This keeps one container from using too many resources on the container host.

* Union Filesystem (UFS) = union filesystem which allows multiple filesystems to be overlaid and to be presented as a single filesystem.

* SELinux = mandatory access control system that is used to protect containers from each other and to protect the container host from its own running containers. Standard SELinux type enforcement is used to protect the host system from running containers. Container processes run as a confined SELinux type that has limited access to host system resources. In addition, sVirt uses SELinux Multi-Category Security (MCS) to protect containers from each other. Each container's processes are placed in a unique category to isolate them from each other. 
 
* Container runtime = SW that manages images and executes containers on a node (e.g.: `runC`, `containerd` - used by docker, `rkt`, `CRI-O`)

* As a matter of fact, Kubernetes doesn't know how to run containers it relies on the container runtime for running and managing containers on a host system...A container runtime is a program that takes a container image and runs the application found inside

* **The container uses its own PID Linux namespace and has a completely isolated process tree from the host OS and its own filesystem**   
`ps aux` from the host shows only the container process and 'ps aux' from the container shows all the processes running inside the container if you want to see the processes running inside the container:`docker container top CONTAINER [ps OPTIONS]`

*LXC* (LinuX Containers) = is an SW virtualization at OS system-level method for running multiple isolated Linux containers.  
*LXD* (system daemon written in GO) provides a REST-like CLI for users to control LXC containers. LXD needs LXC

## Definitions

* Container = segregated user-space environments for running applications isolated from other applications sharing the same host OS.

* Image = read-only templates that contain a runtime environment that includes application libraries and applications. 


# Kubernetes

* K8s is a fully API-drive system, and everything is centered around API calls to **operators**.
* Orchestration is managed through a series of CONTROLLERS **Watch-Loops**, that interrogate K8S API.

> Controller: generic watch loop (running as a thread of the kube-controller-manager) that interrogates Kubernetes API
> Operator: custom Controller

"A service is an operator ( running inside the kube-controller-manager) that listens to the endpoint operator to provide a persistent IP for Pods. Pods have ephemeral IP addresses chosen from a pool."_
```bash
Workload          | The atomic unit of "work" scheduled by a CO. This MAY be a container or a collection of containers. 
```

* It's rather essential to master [Kubernetes lingo](https://blog.stackademic.com/kubernetes-jargon-e1f30b26f2c) and have a good foundation concerning k8s [glossary of terms](https://kubernetes.io/docs/reference/glossary/?fundamental=true) before deep diving

## Request flow:

> Each request to the API Server goes through 3 stages:

* Authentication (x509 client cert, bearer tokens, or even a webhook to an LDAP server)
* Authorization (handled by RBAC) 
* Admission controllers (8–9 by default, the first being the initializer). 

We provide an object definition via `.yml` which is converted by `kubectl` in a JSON payload and sent to the API server. We declare the K8S desired state using `SPEC` field and the K8S system manages the `STATUS` field for objects, at any point in time the K8S Control Plane tries to match the object's desired state with the actual state (SPEC == STATUS field)

### Cluster managers: 
- Docker Swarm
```bash
# docker service is used when managing individual services on a docker swarm cluster
# Stack defines a group of heterogeneous services
docker stack ls
docker stack service <stack_name>
docker service ps <service_name>
```
- Apache Mesos (Marathon is the framework that lets you orchestrate containers)
- Nomad (from HashiCorps)
- Rancher
- Google Borg (which became K8S after being donated to CNCF)
- CloudFoundry


### CNI (Container Network Interface):
**CNI defines how the different nodes and their workloads should communicate aka POD NETWORKS**
- Flannel (without security)
- Weave
- Calico
- Cilium (eBPF)

# Current state

**What is an app?**

- a binary in a VM
- a binary in a container
- a POD in K8S
- multiple containers orchestrated by K8s
- a hosted DB and some lambdas (Serverless)

Apps are very specific to people and organizations. No two apps are the same therefore no two deployments are the same.

* Usually, when deploying an application, you're gonna need more than one tool, a proper version for each tool, updated documentation, and not least of all proper coordination in terms of workflow.

```bash
apt install
terraform apply
helm install
kubectl apply
docker stack deploy
```
## Why do we need a distributed tech stack and architecture?

We work in distributed teams/projects, We even distribute compute resources therefore We have distributed systems/distributed architectures. Introducing microservices...Independent and self-contained services decoupled from each other




