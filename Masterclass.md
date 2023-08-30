# Containers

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
```
"A service is an operator ( running inside the kube-controller-manager) that listens to the endpoint operator to provide a persistent IP for Pods. Pods have ephemeral IP addresses chosen from a pool."
````