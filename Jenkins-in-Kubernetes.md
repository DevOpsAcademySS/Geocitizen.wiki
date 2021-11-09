## Prerequisites
### Docker
Refer to the Docker Engine installation instructions for [Ubuntu] or [your platform].

### Kubernetes
If you don’t have a running Kubernetes cluster, see the [Create a minikube cluster] playbook.

## Create a namespace
```
kubectl create namespace jenkins
```
```
kubectl get namespaces
```
# Install Jenkins with Helm v3
## Prerequisites
### Helm command line interface
To install Helm CLI, follow the instructions from the [Installing Helm] page.
On Ubuntu, we did:
```
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
sudo apt-get install apt-transport-https --yes
echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

## Way1. Configure Helm
(https://www.jenkins.io/doc/book/installing/kubernetes/)
Once Helm is installed and set up properly, add the Jenkins repo as follows:
```
helm repo add jenkinsci https://charts.jenkins.io
helm repo update
```
The helm charts in the Jenkins repo can be listed with the command:
```
helm search repo jenkinsci
```
## Way1. Create a persistent volume
We will create a volume which is called jenkins-pv.
1. Paste the content from [https://raw.githubusercontent.com/installing-jenkins-on-kubernetes/jenkins-volume.yaml] into a YAML formatted file called `jenkins-volume.yaml`.
2. Run the following command to apply the spec:
```
kubectl apply -f jenkins-volume.yaml
```
## Way1. Create a service account
We will create a service account called jenkins:
1. Paste the content from [https://raw.githubusercontent.com/installing-jenkins-on-kubernetes/jenkins-sa.yaml] into a YAML formatted file called `jenkins-sa.yaml`.
2. Run the following command to apply the spec:
```
kubectl apply -f jenkins-sa.yaml
```
## Way2. Install Jenkins
```
helm search repo jenkins
```
use avalable instead of `jenkinsci`
```
helm install jenkins jenkinsci/jenkins
```
follow the instructions will be given in the output to open the app

[Ubuntu]: <https://github.com/DevOpsAcademySS/Geocitizen/wiki/Docker-Installation>
[your platform]: <https://docs.docker.com/engine/install/>
[Create a minikube cluster]: <https://github.com/DevOpsAcademySS/Geocitizen/wiki/Kubernetes.-Intro#create-a-minikube-cluster-with-any-kubernetes-engine>
[Installing Helm]: <https://helm.sh/docs/intro/install/>
[https://raw.githubusercontent.com/installing-jenkins-on-kubernetes/jenkins-volume.yaml]: <https://raw.githubusercontent.com/installing-jenkins-on-kubernetes/jenkins-volume.yaml>
[https://raw.githubusercontent.com/installing-jenkins-on-kubernetes/jenkins-sa.yaml]: <https://raw.githubusercontent.com/installing-jenkins-on-kubernetes/jenkins-sa.yaml>
[https://raw.githubusercontent.com/jenkinsci/helm-charts/main/charts/jenkins/values.yaml]: <https://raw.githubusercontent.com/jenkinsci/helm-charts/main/charts/jenkins/values.yaml>