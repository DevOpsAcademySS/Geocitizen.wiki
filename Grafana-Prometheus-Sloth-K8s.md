# Deploying Grafana, Prometheus and Sloth on GCP Kubernetes cluster.

1. Deploy default K8s cluster on GCP.

    [Deploy K8s cluster on GCP](https://www.youtube.com/watch?v=ZHv1c64PXO4&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi&index=5)

2. Create namespace `monitoring` (you can choose different name)

    `kubectl create namespace monitoring`

3. Install kube-prometheus-stack using helm chart
    
    https://artifacthub.io/packages/helm/prometheus-community/kube-prometheus-stack

    ```
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

    helm repo update

    helm install <choose any name(ex:my-kube-prometheus-stack)> prometheus-community/kube-prometheus-stack --version 19.2.3 -n monitoring

    ```
4. Check if Grafana and Prometheus are working.
    
    Check pods:
    
    `kubectl get pods -n monitoring`

    Check services:

    `kubectl get svc -n monitoring`

5. Check Grafana and Prometheus web interface.

    Get the name of Grafana service (it gonna look like this *\<your helm install name\>-grafana*):

    `kubectl get svc -n monitoring`

    `kubectl port-forward svc/<grafana service> -n monitoring 3000:80`

    Open Grafana web page : http://127.0.0.1:3000

    User: admin
    
    Password: prom-operator

    You can change password in the settings->Users->admin->edit password:

    ![here](https://imgur.com/rmCmemM.png)

    ![users](https://imgur.com/pIFza0U.png)

    ![pass](https://imgur.com/uXehGnI.png)

    Now check Prometheus web page.
    Get the name of Grafana service (it gonna look like this *\<your helm install name\>-kube-prometheus-stack-prometheus*):

    `kubectl get svc -n monitoring`

    `kubectl port-forward svc/<prometheus service> -n monitoring 9090` 
    
    (you can port-forward in the new terminal window or you can just terminate previous port-forward with *Ctrl-C*)

    Go to http://127.0.0.1:9090

    It will look like this:

    ![](https://imgur.com/2PKRDG3.png)

6. Installing Sloth.
    
    [Official repository](https://github.com/slok/sloth)

    [Official site](https://sloth.dev/)

    - Clone sloth repository

        `git clone https://github.com/slok/sloth.git`

    - Apply Sloth **CRD**
        
        `cd sloth`

        `kubectl apply -f ./pkg/kubernetes/gen/crd/sloth.slok.dev_prometheusservicelevels.yaml -n monitoring`

    - Apply Prometheus Operator Rules **CRD**

        `kubectl apply -f ./test/integration/crd/prometheus-operator-crd.yaml -n monitoring`

    - Install Sloth
        - without plugins

            `kubectl apply -f ./deploy/kubernetes/raw/sloth.yaml -n monitoring`
        - with plugins(better)

            `kubectl apply -f ./deploy/kubernetes/raw/sloth-with-common-plugins.yaml -n monitoring`
7. PREDeploy of example SLO.
    In the `sloth` folder go to `examples`

    You will find [ `k8s-getting-started.yml` ](https://github.com/slok/sloth/blob/main/examples/k8s-getting-started.yml) file, It'll look like this :

    ![](https://imgur.com/cdVXiSR.png)

    Edit it, it should look something like this:


    ![](https://imgur.com/dT3OCMV.png)

    You can check it here: [ `k8s-getting-started.yml` ](https://github.com/day4me/devops21/blob/main/k8s-getting-started.yml)
    
    
    ![**Comment:**](http://placehold.it/size/background-hex/foreground-hex?text=a123)

    *All this labels added so Prometheus will see your new SLO rule.*

    *You can get this labels from already existing rules, E.g.:*

    `kubectl get prometheusrules <your rule> -o yaml -n monitoring`

    *To get list of existing rules:*

    `kubectl get prometheusrules -n monitoring`
    (http://placehold.it/size/background-hex/foreground-hex?text=a123)
8. Deploy example SLO
    
    Now you can deploy your edited `k8s-getting-started.yml`, you can do it with command:

    `kubectl apply -f k8s-getting-started.yml -n monitoring` (in examples folder)

    Get SLOs 

    `kubectl -n monitoring get slos`

    Check if your new rule been added

    `kubectl -n monitoring get prometheusrules`

9. Check rule in Prometheus.

    Port-forward Prometheus and got to http://127.0.0.1:9090/rules and search for your new rule, you can just *Ctrl-f* "sloth" (wait a lil bit and refresh page a few times, for rule to appear)

10. Add SLO dashboard to Grafana.

    Open Grafana web interface and import SLO dashboard

    ![](https://imgur.com/3SWExfg.png)

    Write `14348` and press `Load` (it's an example SLO dashboard from **Sloth** devs)

    ![](https://imgur.com/NpEPwIN.png)

    Choose data source

    ![](https://imgur.com/NCu0btD.png)

    And press `Import`

    You'll get something like this:

    ![](https://imgur.com/2dW3VLm.png)



## IF YOU WANT TO ADD Additional Scrape Configuration

First, you will need to create the additional configuration. Name this `prometheus-additional.yaml` or something similar.

```
- job_name: "prometheus"
  static_configs:
  - targets: ["localhost:9090"]
```

Then you will need to make a secret out of this configuration.

`kubectl create secret generic additional-scrape-configs --from-file=prometheus-additional.yaml --dry-run -oyaml > additional-scrape-configs.yaml
`

Next, apply the generated kubernetes manifest

`kubectl apply -f additional-scrape-configs.yaml -n monitoring
`

Finally, you need to add additional configuration to your Prometheus config:

```
export KUBE_EDITOR="vim"
kubectl --namespace=monitoring edit prometheuses <your helm install name>-kube-prometheus-stack-prometheus
```

You'll see something like this:

```
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: prometheus
  labels:
    prometheus: prometheus
spec:
  replicas: 2
  serviceAccountName: prometheus
  serviceMonitorSelector:
    matchLabels:
      team: frontend
```

Add 
```
additionalScrapeConfigs:
    name: additional-scrape-configs
    key: prometheus-additional.yaml
```

after `spec:`

like this:

![](https://imgur.com/6mW4M3j.png)

Save it and close it (**YOU SHOULD KNOW HOW TO DO IT IN VIM**).

Your new target will appear here: http://127.0.0.1:9090/targets

For example: 

BlackBox

![](https://imgur.com/iowFBTy.png)