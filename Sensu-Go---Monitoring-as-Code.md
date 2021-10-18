# Install Sensu
### [Ports]
Sensu backends require the following ports:
* 2379 gRPC protocol
* 2380 gRPC
* 3000 HTTP/HTTPS
* 6060 HTTP/HTTPS
* 8080 HTTP/HTTPS
* 8081 WS/WSS

The Sensu agent uses the following ports:
* 3030 TCP/UDP
* 3031 HTTP
* 8125 UDP

See the description in [Ports] tables in [Sensu Docs]

## Install the Sensu backend
We install the Sensu backend on instance which will perform the monitoring
### 1. [Download]
For Ubuntu/Debian
```
#Add the Sensu repository
curl -s https://packagecloud.io/install/repositories/sensu/stable/script.deb.sh | sudo bash

# Install the sensu-go-backend package
sudo apt-get install sensu-go-backend
```
Also you can [Download] it for other platforms.

### 2. [Configure and start]

```
# Copy the config template from the docs
sudo curl -L https://docs.sensu.io/sensu-go/latest/files/backend.yml -o /etc/sensu/backend.yml

# Start sensu-backend using a service manager
sudo service sensu-backend start

# Verify that the backend is running
service sensu-backend status
```
### 3. [Initialize]
Replace \<username\> and \<password\> with the username and password you want to use:
```
export SENSU_BACKEND_CLUSTER_ADMIN_USERNAME=<username>
export SENSU_BACKEND_CLUSTER_ADMIN_PASSWORD=<password>
sensu-backend init
```
### 4. Open the web UI
After starting the Sensu backend, open the web UI by visiting http://localhost:3000. You may need to replace localhost with the hostname or IP address where the Sensu backend is running.


## [Install sensuctl]
## [Install Sensu agents]


To change backend address to `/etc/sensu/backend.yml` file, uncomment following lines:
```

```

# [Create a check to monitor CPU usage]
# [Send Slack alerts based on your check]
# [Reduce alert fatigue]


[Ports]:               <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#ports>
[Sensu Docs]:          <https://docs.sensu.io/>
[Download]:            <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#1-download>
[Configure and start]: <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#2-configure-and-start>
[Initialize]:          <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#3-initialize>
[Install sensuctl]:    <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#install-sensuctl>
[Create a check to monitor CPU usage]: <https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-schedule/monitor-server-resources/>
[Send Slack alerts based on your check]: <https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-process/send-slack-alerts/>
[Reduce alert fatigue]: <https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-filter/reduce-alert-fatigue/>