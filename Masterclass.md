# Containers

* Containers are the third computing model, after bare metal and virtual machines - and containers are here to stay. Unlike a VM, which provides hardware virtualization, a container provides operating-system-level virtualization by abstracting the "user space," not the entire operating system. The operating system-level architecture is being shared across containers. It's what makes containers so lightweight.

* Understand container and container images:

> Packaging stuff, Dockerfile:
```bash
# interactive shell
docker run -itu 0 dejanualex/kubectl:1.0 sh
```

# Kubernetes

* K8s is a fully API-drive system, and everything is centered around API calls to **operators**.
* Orchestration is managed through a series of CONTROLLERS **Watch-Loops**, thick interrogate K8S API.

> Controller: generic watch loop (running as a thread of the kube-controller-manager) that interrogates Kubernetes API
> Operator: custom Controller

_"A service is an operator ( running inside the kube-controller-manager) that listens to the endpoint operator to provide a persistent IP for Pods. Pods have ephemeral IP addresses chosen from a pool."_
```bash
Workload          | The atomic unit of "work" scheduled by a CO. This MAY be a container or a collection of containers. 
```
## Request flow:

> Each request to the API Server goes through 3 stages:

* Authentication (x509 client cert, bearer tokens, or even a webhook to an LDAP server)
* Authorization (handled by RBAC) 
* Admission controllers (8–9 by default, the first being the initializer). 

We provide an object definition via `.yml` which is converted by `kubectl` in a JSON payload and sent to the API server. We declare the K8S desired state using `SPEC` field and the K8S system manages the `STATUS` field for objects, at any point in time the K8S Control Plane tries to match the object's desired state with the actual state (SPEC == STATUS field)

### Cluster managers: 
- Docker Swarm, 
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




