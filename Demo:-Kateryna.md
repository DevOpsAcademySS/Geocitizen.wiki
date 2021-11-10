## Jenkins
### Where:
- http://localhost:8080/
- geo_test : *



## Sonarqube
### Where:
- http://localhost:9000/
- admin : *
### Set up:
- `kubectl port-forward sonarqube-sonarqube-0 9000:9000 -n sonarqube`



## Sensu Go
### Where:
- http://35.189.240.190/dashboard
- sensu : sensu



## SLO
### Where:
- grafana:
  - http://localhost:3000/
  - admin : prom-operator
- prometheus:
  - http://localhost:9090/
  - http://localhost:9090/rules
  - http://localhost:9090/targets

### Set up:
- https://github.com/DevOpsAcademySS/Geocitizen/wiki/Grafana-Prometheus-Sloth-K8s
- grafana: `kubectl port-forward svc/my-kube-prometheus-stack-grafana -n monitoring 3000:80`
- prometheus: `kubectl port-forward svc/my-kube-prometheus-stack-prometheus -n monitoring 9090`



