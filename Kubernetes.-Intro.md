## Kubernetes 

Kubernetes (K8s) is an open-source system for automating deployment, scaling, and management of containerized applications.

A Kubernetes cluster adds a new automation layer to Jenkins. Kubernetes makes sure that resources are used effectively and that your servers and underlying infrastructure are not overloaded. Kubernetes' ability to orchestrate container deployment ensures that Jenkins always has the right amount of resources available. This section will describe different options to install/run Jenkins on Kubernetes.

Note: the documented approach with Minikube is a Quickstart guide only suited for development and testing purposes. It should not be used for production instances. Configure production instances based on the Kubernetes guidelines.

#### Main Kubernetes Components:

0. Container
1. Pod (object which contains one or more working Containers)
2. Deployment (set of identical Pods, which is needed for Auto Scaling and Container Image updates and which contains minimum set of working Pods)
3. Service (provides access to Pods which run in Deployment, using: ClusterIP/NodePort/LoadBalancer/ExternalName)
4. Nodes (servers)
5. Cluster (logical association of servers (Nodes))

([explanation](https://www.youtube.com/watch?v=ouKaU1B5eKM&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi&index=7))
#
## Prerequisites

To start performing any commands with Kubernetes _cluster_, create and connect to it:
* Create a Kubernetes cluster with any Kubernetes engine:
  * [Azure Kubernetes Service] (AKS) in Azure
  * [Amazon Elastic Kubernetes Service] (EKS) in AWS ([how to](https://www.youtube.com/watch?v=EcVit2Y5ytg&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi&index=3)), 
  * [Google Kubernetes Engine] (GKE) in GCP ([how to](https://www.youtube.com/watch?v=ZHv1c64PXO4&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi&index=4)),
  * or [Minikube](https://minikube.sigs.k8s.io/docs/start/).

Also, you should have [_kubectl_](https://kubernetes.io/ru/docs/tasks/tools/install-kubectl/) installed.

### Log in and connect to cluster
We used [gcloud](https://cloud.google.com/sdk/docs/install):

First, do
```
gcloud init
```
There you need to log in to your gcloud account, choose a project to work with and, optionally, choose default compute region

Then do
```
gcloud services enable container.googleapis.com
gcloud container clusters list
```
```
gcloud container clusters get-credentials <your-cluster-name>
```
Now, you are ready to manage your cluster.
### Pod
See nodes:
```
kubectl get nodes
```
See pods:
```
kubectl get pods
```
Run pod:
```
kubectl run {name} --image={image} --port={port}
```
> Example: `kubectl run hello --image=adv4000/k8sphp:latest --port=80 `

If success, `pod/{name} created` message should be printed

Then, see pods:
```
kubectl get pods
```
To delete pod, execute:
```
kubectl delete pods {name}
```
To see pod info:
```
kubectl describe pods {name}
```
To execute other commands, run:
```
kubectl exec {name} -- {command}
```
> For example, to print date of server, run:  `kubectl exec hello -- date`.

> Or to interactively execute shell in server, run: `kubectl exec -it hello -- sh`

To view pod logs, run:
```
kubectl logs {name}
```
To forward port from your machine (on which you run your kubectl commands) to pod port, run:
```
kubectl port-forward {name} {machine-port}:{pod-port}
```



[Azure Kubernetes Service]: <https://azure.microsoft.com/en-us/services/kubernetes-service/#overview>
[Amazon Elastic Kubernetes Service]: <https://aws.amazon.com/eks/?nc1=h_ls>
[Google Kubernetes Engine]: <https://cloud.google.com/kubernetes-engine>