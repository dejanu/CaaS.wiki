
- managing multiple k8s objects it's hard (versioning yaml :(( ) - helm allows yml templating
- helm chart = helm package (collection of files that describe k8s resources)
- helm repos:
  * https://artifacthub.io/
  * https://bitnami.com/ (VMWare)

- Kustomize (patch k8s obj) `kubectl kustomize .`  vs HELM (package manager)
- HELM2 (using **Tiller** pod inside k8s) vs HELM3 which communicates directly with K8s API server (ditch **Tiller** approach)


```bash

# create chart (structure)
helm create sentence-app

# deploy/install chart sentences: args <release_name> (resource_name>
helm install sentences sentence-app/

# list deplyments/release/apps
helm ls

# list repos
helm repo list

# inspect the chart
helm --pull --untart

#render templates
helm install --dry-run <> <>

helm repo add bitnami https://charts.bitnami.com/bitnami
```