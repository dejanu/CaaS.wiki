### Chapter2

`kubectl run demo --image=dejanualex/gohello --port=9999 --labels app=demo` create deployment named demo . 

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

`kubectl port-forward deploy/demo 9999:888` enable port forwarding in order to `curl http://localhost:9999/`   

`kubectl get pods --selector app=demo`   
`kubectl scale --replicas=0 deployment/demo` scale down . 

Enforce desired state maintain by the controller, can be seen if we try to delete a pod, and the controller will just raise a new pod:  
`kubectl delete pods --selector app=demo` .   
`kubectl delete all --selector app=demo` #clean up



### Chapter4 - k8s objects Service,Deployment,ReplicaSet,Pod


1. Deployment object = Is a declaration of the desired state of the app (image name, number of replicas, ports). One or more PODs form a deployment. 

2. Controller object = ensures that real cluster state == desired state

3. ReplicaSet = manages number of replicas

```
apiVersion: extensions/v1beta1
    kind: Deployment
    metadata:
      name: demo
      labels:
        app: demo
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: demo
      template:
        metadata:
          labels:
            app: demo
        spec:
          containers:
            - name: demo
              image: cloudnatived/demo:hello
              ports:
              - containerPort: 8888
```