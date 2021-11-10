## Kubernetes 

Kubernetes (K8s) is an open-source system for automating deployment, scaling, and management of containerized applications.

A Kubernetes cluster adds a new automation layer to Jenkins. Kubernetes makes sure that resources are used effectively and that your servers and underlying infrastructure are not overloaded. Kubernetes' ability to orchestrate container deployment ensures that Jenkins always has the right amount of resources available. This section will describe different options to install/run Jenkins on Kubernetes.

Note: the documented approach with Minikube is a Quickstart guide only suited for development and testing purposes. It should not be used for production instances. Configure production instances based on the Kubernetes guidelines.

#### Main Kubernetes Components:

0. Container
1. [Pod] (object which contains one or more working Containers)
2. [Deployment] (set of identical Pods, which is needed for Auto Scaling and Container Image updates and which contains minimum set of working Pods)
3. [Service] (provides access to Pods which run in Deployment, using: ClusterIP/NodePort/LoadBalancer/ExternalName)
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

* Log in to gcloud and connect to cluster:

We used [gcloud](https://cloud.google.com/sdk/docs/install):

First, do
```
gcloud init
```

> There you will need to log in to your gcloud account, choose a project to work with and, optionally, choose default compute region

Then do
```
gcloud services enable container.googleapis.com
gcloud container clusters list
```
```
gcloud container clusters get-credentials <your-cluster-name>
```
Now, you are ready to manage your cluster.




## Pod
source: [ADV-IT](https://www.youtube.com/watch?v=kGwe8IEDiX4&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi&index=8)
#### See nodes:
```
kubectl get nodes
```
#### See pods:
```
kubectl get pods
```
#### Run pod:
```
kubectl run {name} --image={image} --port={port}
```
> Example: `kubectl run hello --image=adv4000/k8sphp:latest --port=80 `

If success, `pod/{name} created` message should be printed

Then, see pods:
```
kubectl get pods
```
#### To delete pod, execute:
```
kubectl delete pods {name}
```
#### To see pod info:
```
kubectl describe pods {name}
```
#### To execute other commands, run:
```
kubectl exec {name} -- {command}
```
> For example, to print date of server, run:  `kubectl exec hello -- date`.

> Or to interactively execute shell in server, run: `kubectl exec -it hello -- sh`

#### To view pod logs, run:
```
kubectl logs {name}
```
#### To forward port from your machine (on which you run your kubectl commands) to pod port, run:
```
kubectl port-forward {name} {machine-port}:{pod-port}
```
#### Create pod from file config:
```
kubectl apply -f <pod-manifest-file>.yaml
```
Manifest file example:
```
apiVersion: v1
kind: Pod
metadata:
  name: sonarqube-pod
spec:
  containers:
    - name: sonarqube-container
      image: sonarqube
      ports:
        - containerPort: 80
```
As you remember, pod can use more containers, so you can decribe so many as you need.

After apply, you can start using your pod. For example, do [port-forwarding] to view app in browser.

#### Delete pod created from file:
```
kubectl delete -f <pod-manifest-file>.yaml
```





## Deployment
source: [ADV-IT](https://www.youtube.com/watch?v=l2byGad0Kk4&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi&index=9)
#### See deployments:
```
kubectl get deployments
```
or
```
kubectl get deploy
```
#### Create deployment:
```
kubectl create deployment <deployment-name> --image <image-name>
```
Deployment created pod. 

So, see pods:
```
kubectl get pods
```
See pod description:
```
kubectl describe pods {name}
```
See deployment description:
```
kubectl describe deployments {name}
```
#### Scale deployment:
```
kubectl scale deployment <deployment-name> --replicas <pods-number>
```
Now, check new amount of pods:
```
kubectl get pods
```
```
kubectl get deployments
```
#### See replicas set:
```
kubectl get rs
```
If you delete pod, another will be recreated immediately.

Deployment will constantly keep pods number as set while scaling.

#### To autoscale deployment, do:
```
kubectl autoscale deployment <deployment-name> --min=<min-pods> --max=6 --cpu-percent=80
```
#### See horizontal pod autoscalers:
```
kubectl get hpa
```
We can update images in deployments.

#### See deployments history:
```
kubectl rollout history deployment/<deployment-name>
```
#### See deployment status:
```
kubectl rollout status deployment/<deployment-name>
```
#### Change image:
Get deployment`s container name:
```
kubectl describe deployments <deployment-name>
```
Change image in deployment`s containers:
```
kubectl set image deployment/<deployment-name> <container-name>=<new-image-name>
```
Check decription:
```
kubectl describe deployments <deployment-name>
```
Check deployment`s rollout status:
```
kubectl rollout status deployment/<deployment-name>
```
Now, you can check rollout history:
```
kubectl rollout history deployment/<deployment-name>
```
#### Reroll to previous rollout (do rollback):
```
kubectl rollout undo deployment/<deployment-name>
```
```
kubectl rollout status deployment/<deployment-name>
```
```
kubectl describe deployments <deployment-name>
```
#### Update deployment's image (when image version set to `latest`, but is not latest):
```
kubectl rollout restart deployment/<deployment-name>
```
#### Create deployment from manifest file:
```
kubectl apply -f <deployment-manifest-file>.yaml
```
See manifests exapmles [here](https://imgur.com/5OuTJ5B)
#### Kill deployment from manifest file:
```
kubectl delete -f <deployment-manifest-file>.yaml
```
#### Delete deployment:
```
kubectl delete deployments <deployment-name>

```
Delete all deployments:
```
kubectl delete deployment --all
```




## Service 
source: [ADV-IT](https://www.youtube.com/watch?v=MRNGw08i6S4&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi&index=10)

#### Create ClusterIP service:
```
kubectl expose deployment <deployment-name> --type=ClusterIP --port 80
```
```
kubectl get services
```
or
```
kubectl get svc
```
Now you can see content of service app:
```
curl <service-ip>
```
To delete service, run:
```
kubectl delete svc <service-name>
```
Deployment should still be up:
```
kubectl get deploy
```

#### Create NodePort service:
```
kubectl expose deployment <deployment-name> --type=NodePort --port 80
```
```
kubectl get svc
```
Now you can view app via <node-ip>:<node-port>. <node-port> is in PORT(S) column, after `:`.
> For example, if service's `PORT(S)` is `80:30363/TCP`, <node-port> is 30363.
```
kubectl delete svc <service-name>
```

#### Create LoadBalancer service:
```
kubectl expose deployment <deployment-name> --type=LoadBalancer --port 80
```
```
kubectl get svc
```
That's it. Wait until EXTERNAL-IP is pending. Then, go to EXTERNAL-IP. It is your service's LoadBalancer's ip.

Use manifest files to create services:
[ADV-IT github](https://github.com/adv4000/k8s-lessons/tree/master/Lesson-10-Services)



[Pod]: <https://github.com/DevOpsAcademySS/Geocitizen/wiki/Kubernetes.-Intro#pod>
[Deployment]: <https://github.com/DevOpsAcademySS/Geocitizen/wiki/Kubernetes.-Intro#deployment>
[Service]: <https://github.com/DevOpsAcademySS/Geocitizen/wiki/Kubernetes.-Intro#service>

[Azure Kubernetes Service]: <https://azure.microsoft.com/en-us/services/kubernetes-service/#overview>
[Amazon Elastic Kubernetes Service]: <https://aws.amazon.com/eks/?nc1=h_ls>
[Google Kubernetes Engine]: <https://cloud.google.com/kubernetes-engine>
[port-forwarding]: <https://github.com/DevOpsAcademySS/Geocitizen/wiki/Kubernetes.-Intro/_edit#to-forward-port-from-your-machine-on-which-you-run-your-kubectl-commands-to-pod-port-run>