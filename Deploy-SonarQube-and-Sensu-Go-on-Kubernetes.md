## Infrastructure preparation
1. **Install [Minikube](https://kubernetes.io/uk/docs/tasks/tools/install-minikube/) or [gcloud](https://cloud.google.com/sdk/docs/install)**

1. **Install [kubectl](https://kubernetes.io/ru/docs/tasks/tools/install-kubectl/)**

1. **Install and configure Docker**

   ```
   sudo apt install docker.io
   sudo usermod -aG docker $USER
   ```

1. **Create cluster**

   Using minikube:
   `minikube start`

   Using GCP:
   `gcloud container clusters create test`

## Deploy SonarQube

To install the Helm Chart from our Helm Repository, you can use the following commands:

```
helm repo add sonarqube https://SonarSource.github.io/helm-chart-sonarqube
helm repo update
kubectl create namespace sonarqube
helm upgrade --install -n sonarqube sonarqube sonarqube/sonarqube
export POD_NAME=$(kubectl get pods --namespace sonarqube -l "app=sonarqube,release=sonarqube" -o jsonpath="{.items[0].metadata.name}")
kubectl port-forward $POD_NAME 8080:9000 -n sonarqube
```
Check it by [http://127.0.0.1:8080](http://127.0.0.1:8080)
## Deploy Sensu Go
1. **Deploy a Sensu staging environment (Kubernetes Statefulset).**

   Create [`sensugo.yml`](https://git.io/JPpw8) and deploy a Sensu cluster using `kubectl`:

   ```shell
   $ kubectl create namespace sensu-example
   $ kubectl --namespace sensu-example apply -f sensugo.yml
   ```

1. **Verify your Sensu staging environment**.

   Obtain the Sensu backend load balancer IP address using `kubectl`:

   ```shell
   $ kubectl get services/sensu-lb --namespace sensu-example
   NAME       TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)                                      AGE
   sensu-lb   LoadBalancer   10.27.248.95   <ip>     8080:31134/TCP,8081:30968/TCP,80:30090/TCP   52s
   ```
1. **Download and configure `sensuctl`**.

   Please visit https://sensu.io/downloads to download the Sensu CLI (`sensuctl`) for your workstation.

   Once installed, you may configure `sensuctl` using this IP address you obtained in the previous step.

   ```
   sensuctl configure -n \
   --username 'sensu' \
   --password 'sensu' \
   --namespace default \
   --url 'http://<ip>:8080'
   ```
