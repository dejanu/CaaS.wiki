GCP cheatsheet

**gcloud SDK**
```bash
## Cloud Shell is a VM that with gcloud sdk
sudo apt-get install google-cloud-sdk
gcloud beta interactive
gcloud compute project-info describe --project $(gcloud config get-value core/project)
gcloud components list
```
**List/set gcp project**
```bash
gcloud projects create <PROJECT_ID> --organization=<ORGANIZATION_ID>
gcloud config list project
gcloud config set project <my-project>
```
**Get project id**
```bash
export PROJECT_ID=$(gcloud config get-value core/project)
export PROJECT_ID=$(gcloud info --format='value(config.project)')
export PROOJECT_ID=$(gcloud config list --format 'value(core.project)')
```

**Get/Set compute zone/region**
```bash
gcloud config get-value compute/region
gcloud config get-value compute/zone

gcloud config set compute/zone us-east1-d
gcloud config set compute/region us-east1
```
**Enable API**
```bash
gcloud services enable texttospeech.googleapis.com
```

***

## Compute Engine (Iaas)

**create VM's**
```bash
# create compute instances Linux (Debian,Ubuntu, Suse, Red Hat, CoreOS) and Windows Server, on Google infrastructure
gcloud compute instances create <VN_NAME> --machine-type n1-standard-2 --zone us-central1-c
gcloud compute instances create gcelab2 --machine-type n1-standard-2 --zone $ZONE
gcloud compute instances create lamp-1-vm --machine-type n1-standard-2 --zone=us-central1-a --tags="Allow HTTP traffic"
```

**create VM's with startup script**
```bash
gcloud compute instances create www1 \
  --image-family debian-9 \
  --image-project debian-cloud \
  --zone us-central1-a \
  --tags network-lb-tag \
  --metadata startup-script="#! /bin/bash
    sudo apt-get update
    sudo apt-get install apache2 -y
    sudo service apache2 restart
    echo '<!doctype html><html><body><h1>www1</h1></body></html>' | tee /var/www/html/index.html"
```

**ssh into machine**
```bash
gcloud compute ssh <VM_NAME> --zone us-central1-c
```

- A managed instance group uses an instance template to create a group of identical instances

***

## GKE (K8s Engine)

**Create k8s cluster**

```bash
## K8s environment consists of multiple machines (Compute Engine instances) grouped to form a container cluster
gcloud container clusters create [CLUSTER-NAME]

gcloud container clusters create hello-world \
                --num-nodes 2 \
                --machine-type n1-standard-1 \
                --zone us-central1-a
```

**List k8s cluster**
```bash
gcloud container clusters list
```
**Fetch cluster auth data for kubeconfig**
```bash
gcloud container clusters get-credentials [CLUSTER-NAME]
```

**Create deployment object IMPERATIVE for deploying stateless applications**
```bash
kubectl create deployment hello-node \
    --image=gcr.io/PROJECT_ID/IMAGE_NAME:TAG

kubectl create deployment hello-server --image=gcr.io/google-samples/hello-app:1.0
```

**Create service**
```bash
# provide public IP and in order to access nodes from external 
kubectl expose deployment hello-node --type="LoadBalancer" --port=8080

```

**Create deployment and service DECLARATIVE**
```bash
kubectl create -f deployment.yaml
kubectl create -f service.yaml
```

**Delete deployment**
```bash
gcloud deployment-manager deployments delete <DEPLOYMENT_NAME> --delete-policy=DELETE
```

**Restart deployment**
```bash
kubectl rollout restart deployment/<DEPLOYMENT_NAME>

#interactive rollout
kubectl edit deployments/<DEPLOYMENT_NAME>
```

**Scale deployment (replicasets)**
```
kubectl scale --current-replicas=1 --replicas=3 deployment/<DEPLOYMENT_NAME>
```
**Get external IP, nodes, pods**
```bash

kkubectl cluster-info
kubectl get pods
kubectl get svc
kubectl get replicasets
kubectl get deployments
# repica set
kubectl get rs

# check pod running images:
kubectl get pods -o=jsonpath='{range .items[*]}{"\n"}{.metadata.name}{":\t"}{range .spec.containers[*]}{.image}{", "}{end}{end}' |sort

# create k8s namespace
kubectl create ns <NAMESPACE>

```

***

## Cloud Source Repos

**Application source code**
```bash
git init
git remote add origin [your-repository]
git pull [your-repository]
```

**Create repo**
```bash
# create source repo sample-app https://source.developers.google.com/p/$PROJECT/r/sample-app
gcloud source repos create sample-app
```

***

## App Engine (PaaS)

```bash
# App Engine standard environment is based on container instances (preconfigured with one of several available runtimes Java 7, Java 8, Python 2.7, Go and PHP)) running on Google's infrastructure.

# App Engine is a serverless compute platform that is fully managed to scale up and down as workloads demand

```
**Deploy https://github.com/GoogleCloudPlatform/golang-samples/tree/master/appengine/go11x/helloworld to app Engine**
```bash

gcloud components install app-engine-go

# need app.yml which will define the runtime: go115 
gcloud app deploy
gcloud app deploy app.yaml --project $PROJECT_ID -q

# launch browser
gcloud app browse
```
```bash
# app.yaml

runtime: go113

handlers:
- url: /.*
  secure: always
  script: auto

env_variables:
  PORT: "8080"
```
***

## Cloud Functions (FaaS)

**index.js cloud function**
```js
/**
* Background Cloud Function to be triggered by Pub/Sub.
* This function is exported by index.js, and executed when
* the trigger topic receives a message.
*
* @param {object} data The event payload.
* @param {object} context The event metadata.
*/
exports.helloWorld = (data, context) => {
const pubSubMessage = data;
const name = pubSubMessage.data
    ? Buffer.from(pubSubMessage.data, 'base64').toString() : "Hello World";

console.log(`My Cloud Function: ${name}`);
};
```

**Create storage bucket and deploy function to bucket**
```bash
gsutil mb -p [PROJECT_ID] gs://[BUCKET_NAME]


gcloud functions deploy helloWorld \
  --stage-bucket [BUCKET_NAME] \
  --trigger-topic hello_world \
  --runtime nodejs8

#verify function status
gcloud functions describe helloWorld

# test function/ check logs
DATA=$(printf 'Hello World!'|base64) && gcloud functions call helloWorld --data '{"data":"'$DATA'"}'
gcloud functions logs read helloWorld
```
============================================================================================================================================================================================================================================================================================
SETUP AND CONFIGURE CLOUD ENVIRONMENTS

```bash

# Create VPC griffin-dev-vpc with 2 subnets griffin-dev-wp and griffin-dev-mgmt

gcloud compute networks create griffin-dev-vpc --subnet-mode=custom
gcloud compute networks subnets create griffin-dev-wp --network=griffin-dev-vpc --range=192.168.16.0/20
gcloud compute networks subnets create griffin-dev-mgmt --network=griffin-dev-vpc --range=192.168.32.0/20


# Create a bastion host (jump server) basically a VM 2 NICs one griffin-dev-mgmt and the other connected to griffin-prod-mgmt

gcloud compute instances create bastion-vm --machine-type=n1-standard-1 --subnet=griffin-dev-mgmt

# griffin-dev-vpc/griffin-prod-mgmt firewall rule for tcp 22 for SSH
gcloud compute --project=$PROJECT_ID firewall-rules create griffin-prod --direction=INGRESS --priority=1000 --network=griffin-prod-vpc --action=ALLOW --rules=tcp:22 --source-ranges=0.0.0.0/0

gcloud compute --project=$PROJECT_ID firewall-rules create griffin-dev --direction=INGRESS --priority=1000 --network=griffin-dev-vpc --action=ALLOW --rules=tcp:22 --source-ranges=0.0.0.0/0

# Connect to the created griffin-dev-db SQL instance
gcloud sql connect griffin-dev-db --user=root

# Create a 2 node cluster (n1-standard-4) called griffin-dev, in the griffin-dev-wp subnet, and in zone us-east1-b:

gcloud container clusters create griffin-dev --num-nodes=2 --machine-type=n1-standard-1 --zone=us-east1-b --network=griffin-dev-vpc --subnetwork=griffin-dev-wp


# Copy all files from gs://cloud-training/gsp321/wp-k8s
gsutil cp -r gs://cloud-training/gsp321/wp-k8s .
```
