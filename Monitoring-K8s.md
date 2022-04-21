# Monitoring in K8s using Prometheus


*  This CRD is a part of Prometheus (in bundle-monitoring)  - It is only possible to apply a ServiceMonitor if this CRD Prometheus Operator has been deployed in Kubernetes cluster
```bash
# check if prometheus operator is deployed

kubectl get crd -A | grep servicemonitors
kubectl get customresourcedefinitions.apiextensions.k8s.io servicemonitors.monitoring.coreos.com
```

* ServiceMonitor and PodMonitor can be created in any namespace, as long as the Prometheus Operator has permissions to find it
* A PodMonitoring CR scrapes targets only in the namespace the CR is deployed in. 
* To scrape targets in multiple namespaces, deploy the same PodMonitoring CR in each namespace
```bash
kubectl get podmonitoring -A
kubectl get servicemonitor -A
```

# Monitoring RabbitMQ 

* General stuff. What RabbitMQ metrics are available ?
    - Node metrics
    - Queue metrics
    - Cluster-wide metrics

* To enable monitoring

RabbitMQ management plugin provides an HTTP-based API for the management and monitoring of RabbitMQ nodes and clusters

```bash
# Node restart is not required after plugin activation
rabbitmq-plugins enable rabbitmq_management
```

# Synergy stuff
If you have created the silver bullet dashboard which could be applied to any Synergy cluster, then we could also add it so that it comes natively with Synergy?

"4.20 Custom or third party dashboards for Grafana" in the OPM