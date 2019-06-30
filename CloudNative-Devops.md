### Chapter2

`kubectl run demo --image=dejanualex/gohello --port=9999 --labels app=demo` create deployment named demo or
`kubectl run alex --image=dejanualex/gohello`

`kubectl get deployments` see all active deployments in your current Namespace . 

`kubectl describe deployments/demo` display more info (image,mount,volumes) about Deployment . 
```bash
Name:                   demo
Namespace:              default
CreationTimestamp:      Thu, 23 May 2019 00:48:27 +0300
Labels:                 app=demo
Annotations:            deployment.kubernetes.io/revision=1
Selector:               app=demo
Replicas:               1 desired | 1 updated | 1 total | 1 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=demo
  Containers:
   demo:
    Image:        dejanualex/gohello
    Port:         9999/TCP
    Host Port:    0/TCP
    Environment:  <none>
    Mounts:       <none>
  Volumes:        <none>
```

`kubectl port-forward deploy/demo 9999:888` enables port forwarding in order to `curl http://localhost:9999/`   

`kubectl get pods --selector app=demo`   
`kubectl scale --replicas=0 deployment/demo` scale down . 

Enforce desired state maintain by the controller, can be seen if we try to delete a pod, and the controller will just raise a new pod:  
`kubectl delete pods --selector app=demo` .   
`kubectl delete all --selector app=demo` #clean up



### Chapter4 - k8s objects Service,Deployment,ReplicaSet,Pod


1. Deployment object = Is a declaration of the desired state of the app (image name, number of replicas, ports). One or more PODs form a deployment. 

2. Controller object = ensures that real cluster state == desired state

3. ReplicaSet = manages number of replicas

`kubectl apply -f deployment.yml` declarative approach (opposite to kubectl create imperative approach) which creates a deployment with 3 nginx PODS , where deployment.yml is:

```

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.7.9
        ports:
        - containerPort: 80

```

Or for dejanuale/gohello `kubect create -f gohello.yml` where gohello.yml is:
```yml
--- 
apiVersion: v1
kind: Pod
metadata: 
  labels: 
    app: myapp
    type: api
  name: myapp-pod
spec: 
  containers: 
    - 
      image: dejanualex/gohello
      name: gohello
```