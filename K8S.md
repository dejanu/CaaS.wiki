## K8S

* Enforce the desired state management, by which I mean that we can feed the cluster services of a specific configuration, and it will be up to the cluster services to go out and run that configuration in the infrastructure.

* Orchestration is managed through a series of CONTROLLERS aka. **Watch-Loops**. CONTROLLERS interrogate K8S API.

* Playground: [https://labs.play-with-k8s.com/](https://labs.play-with-k8s.com/)

![k8s architecture](https://cdn-images-1.medium.com/max/800/1*FSWh9wJLuVuKcXQB97xiJA.png)


### Cluster managers: 
- Docker Swarm, 
- Apache Mesos (Marathon is the framework that lets you orchestrate containers)
- Nomad (from HashiCorps)
- Rancher
- Google Borg (which became k8s after being donated to CNCF)


### CNI (Container Network Interface) 
**CNI defines how the different nodes and their workloads should communicate aka POD NETWORKS**
- Flannel (without security)
- Weave
- Calico
- Cilium (eBPF)

```bash
%delete configuration certificates and profiles
$ rm -rf ~/.minikube
%  get IP address of your cluster
$ minikube ip
$ minikube start 
```

### Architecture
- one or more master nodes and one or more worker nodes

**Master** - responsible for running the control plane
1. etcd = distributed key-value store for cluster-state and configuration management
2. controller = daemonized control loop which supervises cluster state, desired state == current state (SPEC == STATUS)
3. scheduler = schedule work to different workers 
4. API server = provides REST API in order to talk with the cluster


**Worker** - runs pods
1. kubelet = process which receives requests from API server to run containers and watch them on local nodes
2. kuber-proxy = process that manages the networking rules, provides unique IPs to pods
3. container runtime = docker or even rkt  


Each request to API Server goes through 3 stages:
- we provide an object definition via .yml which is converted by `kubectl` in a JSON payload and sent to the API server. We declare the K8S desired state using `SPEC` field and K8S system manages the `STATUS` field for objects, at any point in time the K8S Control Plane tries to match the object's desired state with the actual state (SPEC == STATUS field)

1. Authentication = log-in user

2. Authorization = authorize API requests

3. Admission Control = Software modules that can modify or reject the requests based on some additional checks, like Quota


### Object Model: Service > Deployment > ReplicaSet > Pod

- we provide an object definition via .yml which is converted by kubectl in a JSON payload and sent to API server
- we declare the desired cluster state using SPEC field and K8S system manages the STATUS field of objects
- at any point in time the K8S Control Plane tries to match the objects desired state with actual state (SPEC == STATUS field)

_Object Types_:

1. Controller: Deployment, ReplicaSets:
   * ReplicationController = is a part of the master controller manager, that manages the no of PODS. Only equality-based selectors
    * ReplicaSet(next-gen) = support equality-based and set based selectors
    * Deployment = is a part of the master controller manager, declarative update to Pods and ReplicaSets for rolling update fashion . The run command creates a deployment based on the parameters specified, such as the image or replicas. This deployment is issued to the K8s master which launches the Pods and containers required. `kubectl run deplymentName --image=katacoda/docker-http-server:latest --replicas=1`

2. Namespace = provides a way to divide cluster resources (partition cluster in sub-clusters)

3. Pod = single instance of app, logical collection of containers which share the same network space and mount the same volume

4. Labels {k:v} are attached to objects, but the do not provide uniqueness to objects, the labels are used only tag and select objects
  e.g: {app:frontend, env:dev}

5. Selectors : Equality-Based (== or !=) and Set-based (in, notin)

6. Service = provide load balancing for pods

### Chapter9: Services

Service = k8s obj that logically groups pods and a policy to access them (using labels and selectors app == frontend) provide:
- common access points to the pods from external.
- load balancing for pods by selecting the pods for forwarding traffic


Pods are ephemeral, they don't have self-healing mechanism, the controller creates new pods.  

**Service name - name for group of pods e.g:**
```yml
service name:
	frontend-svc
selectors:
	app==frontend (label app has value frontend)
```

- By default each service get an IP address VIP which is routable inside the cluster aka ClusterIP 

- Service endpoint (pods_IP:port)

Service discovery at runtime via:
* ENV vars
* DNS (my-svc.my-namespace.svc.cluster.local)

ServiceType:

  - ClusterIP (default one, the service is available only internal)
  - NodePort (ClusterIP + dynamically assigns a static port from range 30000- 32767, makes service available for external) `kubectl expose deployment first-deployment --port=80 --type=NodePort`
  - LoadBalancer (ClusterIP + exposes the service externally, load balancer is configured automatically with the support from the underlying infrastructure  )
  - ExternalIP
  - ExternalName



- Kube-proxy = daemon which runs on workers and manages the IP-tables .

- Service discovery (done at runtime)
   * ENV variables
   * DNS : my-svc.my-namespace.svc.cluster.local


### Chapter10:  Liveness and Readiness Probes.

- kubelet controls the health of the app inside the Pod's containers using liveness and readiness probe (in case of application deadlock or memory pressure)
- Liveness probes (restart policy):
  * command
```yml

livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 3
      periodSeconds: 5
```
  * HTTP request
```yml
livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
        httpHeaders:
        - name: X-Custom-Header
          value: Awesome
      initialDelaySeconds: 3
      periodSeconds: 3
```
  * TCP liveness Probe
```yml
livenessProbe:
      tcpSocket:
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 20
```
- Readiness probe (receive traffic policy from k8s services, meaning that app service is ready):  


### Chapter11:  PersistentVolume and PersistentVolumeClaim  

- Pods are ephemeral resulting that all data stored inside a container us deleted if the container crashes.
- Volume = directory backed by a storage medium (storage medium and content are determined by Volume Type).  A directory which is mounted inside a Pod is backed by the underlying Volume Type.  
- Volume is attached to a Pod and it's shared among the containers of that Pod and has the _same life span as the Pod_  

- Volume Type = decides the properties if the directory which is mounted inside a Pod:
  - emptyDir: if the Pod dies the content of emptyDir is deleted forever
  - hostPath: share directory between host and Pod, if the Pod dies the content of the volume is still available on the host
  - secret: pass passwords to Pods
  - persistentVolumeClaim: API resource type used to consume Volumes aka a request for storage by a user
  - PersistentVolume: API resource type for users and admins in order to manage Volumes storage

- A user requests storage resource (based on size, access mode) using PersistentVolume . Once a suitable PersistentVolume is found it's bound to a PersistentVolumeClaim then the resource can be used in a Pod.

- To manage volume use PersistentVolume API and to consume volume(storage) use PersistentVolumeClaim API   

## CSI (Container Storage Interface) standard for different orchestrators 

| Term              | Definition                                       |
|-------------------|--------------------------------------------------|
| Volume            | A unit of storage that will be made available inside of a CO-managed container, via the CSI.                          |
| Block Volume      | A volume that will appear as a block device inside the container.                                                     |
| Mounted Volume    | A volume that will be mounted using the specified file system and appear as a directory inside the container.         |
| CO                | Container Orchestration system, communicates with Plugins using CSI service RPCs.                                     |
| SP                | Storage Provider, the vendor of a CSI plugin implementation.                                                          |
| RPC               | [Remote Procedure Call](https://en.wikipedia.org/wiki/Remote_procedure_call).                                         |
| Node              | A host where the user workload will be running, uniquely identifiable from the perspective of a Plugin by a node ID. |
| Plugin            | Aka “plugin implementation”, a gRPC endpoint that implements the CSI Services.                                        |
| Plugin Supervisor | Process that governs the lifecycle of a Plugin, MAY be the CO.                                                        |
| Workload          | The atomic unit of "work" scheduled by a CO. This MAY be a container or a collection of containers.                   |

- While defining the Pod, we **can** give a logical name to a port in a Deployment
- We can change the port number while forwarding the requests from a Service to the connected Pods   


### Chapter13:  ConfigMaps and Secrets

- While deploying an app, we may need to pass runtime parameters like configuration details, passwords etc. 
- ConfigMaps = allows to decouple the configuration details from the container image, we can pass config details as key-value pairs, which can be later consumed by Pods or controllers
- We can create ConfigMaps from:
  - literal values: `$ kubectl create configmap my-config --from-literal=key1=value1 --from-literal=key2=value2`
  - from YAML configuration file
- We inject the env variable inside the Pod while creating the Deployment
- Secret: each object data must be encoded using base64. If we want to have a configuration file for our Secret, we must first get the base64 encoding for our password: `$ echo mysqlpassword | base64` and in data field of secret config file with but the encoded password: bXlzcWxwYXNzd29yZAo=
- We can have secrets inside the Pod from env variables and from mounted volume  

### Chapter14: Ingress " a collection of rules that allow inbound connection to reach the cluster Services"  

- allows us to decouple the routing rules from the app -> update the app without worrying about the external access
- Ingress controller - app which watches the Master's Node API server for changes in Ingress resources
- to allow inbound connection to reach cluster Service, Ingress configure Layer 7Http and provides: TLS, Name-based (blue.example.com)  virtual hosting, Path-based routing, Fan Out rules (example.com/blue)
- with Ingress, the users don't connect directly to a Service, instead they reach the Ingress endpoint and the request is forwarded to the respective Service


----------------------------------------------------

### Kubernetes CLI:

```bash
$ kubectl get namespaces ( two default Namespaces: kube-system and default - objects of any other Namespace besides the ones created by K8S system)
$ kubectl config get-contexts
$ kubectl cluster-info
$ kubectl get nodes
$ kubectl get pods (list all pods in the given Namespace)
$ kubectl describe pod pod_name (view pod's configuration)
$ kubectl get pods -l k8s-app=webserver (list pods based on labels, webserver is app/deployment name)
$ kubectl delete deployments webserver
$ kubectl create -f webserver.yaml (create deployment and pass a file as object specification)
$ kubectl run hello-minikube 
$ kubectl get deployments (list the Deployments, ReplicaSets, and Pods)
$ kubectl get replicasets (list all the ReplicaSets in the given Namespace)
$ kubectl get svc (list all services)
$ kubectl config view
$ kubectl get services (Service can be exposed by type in ServiceSpec--type NodePort, Cluster IP, LoadBalancer
$ kubectl run first-deployment --image=katacoda/docker-http-server --port=80
```





