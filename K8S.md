### Tool stack
* Cluster managers: Docker Swarm, Apache Mesos, Google Borg
* Package manger: Kubernetes Helm
* All-in-one cluster = Minikube (runs a single node k8s cluster)

### Architecture
- one or more master nodes and one or more worker nodes

**Master** - responsible for running the control plane
1. etcd = distributed key-value store for cluster-state and configuration management
2. controller = daemonized control loop which supervises cluster state, desired state == current state (SPEC == STATUS)
3. scheduler = schedule work to different workers 
4. API server = provides REST API in order to talk with the cluster


**Worker** - runs pods
1. kubelet = process which receives request from API server to run containers and watch them on local nodes
2. kuber-proxy = process that manages the networking rules, provide unique IP's to pods
3. container runtime = docker or even rkt  


Each request to API Server, goes through 3 stages:

*Authentification = log in user

*Authorization = authorize API requests

*Admission Control = Software modules that can modify or reject the requests based on some additional checks, like Quota


### Object Model: Service > Deployment > ReplicaSet > Pod

- we provide an object definition via .yml which is converted by kubectl in a JSON payload and sent to API server
- we declare the desired cluster state using SPEC field and K8S system manages the STATUS field of objects
- at any point in time the K8S Control Plane tries to match the objects desired state with actual state (SPEC == STATUS field)

_Object Types_:

1. Controller: Deployment, ReplicaSets:
   * ReplicationController = is a part of the master controller manager, that manages the no of PODS. Only equality-based selectors
    * ReplicaSet(next-gen) = support equality-based and set based selectors
    * Deployment = is a part of the master controller manager, declarative update to Pods and ReplicaSets for rolling update fashion

2. Namespace = provides a way to divide cluster resources (partition cluster in sub-clusters)

3. Pod = single instance of app, logical collection of containers which share the same network space and mount the same volume

4. Labels {k:v} are attached to objects, but the do not provide uniqueness to objects, the labels are used only tag and select objects
  e.g: {app:frontend, env:dev}

5. Selectors : Equality-Based (== or !=) and Set-based (in, notin)

6. Service = provide load balancing for pods

### Chapter9: Services

Service = k8s obj that logically groups pods and a policy to access them (using labels and selectors app == frontend)

provide:
- common access points to the pods from external.
- load balancing for pods by selecting the pods for forwarding trafic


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

- ClusterIP (default one)
- NodePort (ClusterIP + a port from range 30000- 32767, makes service available for external)
- LoadBalancer
- ExternalIP
- ExternalName



- Kube-proxy = daemon which runs on workers and manages the IP-tables .

- Service discovery (done at runtime)
   * ENV variables
   * DNS : my-svc.my-namespace.svc.cluster.local
----------------------------------------------------

### Kubernetes CLI:

```bash
$ kubectl get namespaces ( two default Namespaces: kube-system and default - objects of any other Namespace besides the ones created by K8S system)
$ kubectl  config get-contexts
$ kubectl cluster-info
$ kubectl get nodes
$ kubectl get pods
$ kubectl run hello-minikube 
$ kubectl get deployments
$ kubectl config view
$ kubectl get services (  Service can be exposed by type in ServiceSpec--type NodePort, Cluster IP, LoadBalancer
```





