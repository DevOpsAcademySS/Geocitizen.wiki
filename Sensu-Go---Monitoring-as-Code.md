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
To install sensuctl:
```
# Add the Sensu repository
curl -s https://packagecloud.io/install/repositories/sensu/stable/script.deb.sh | sudo bash

# Install the sensu-go-cli package
sudo apt-get install sensu-go-cli
```
To start using sensuctl, run sensuctl configure and log in with your user credentials, namespace, and Sensu backend URL
```
sensuctl configure -n --username 'YOUR_USERNAME' --password 'YOUR_PASSWORD' \
--namespace default \
--url 'http://127.0.0.1:8080'
```
Run `sensuctl config view` to view your user profile.

## [Install Sensu agents]
We install Sensu agents on instances which want to monitor
### 1. Download
```
# Add the Sensu repository
curl -s https://packagecloud.io/install/repositories/sensu/stable/script.deb.sh | sudo bash

# Install the sensu-go-agent package
sudo apt-get install sensu-go-agent
```
### 2. Configure and start
```
# Copy the config template from the docs
sudo curl -L https://docs.sensu.io/sensu-go/latest/files/agent.yml -o /etc/sensu/agent.yml
```
You can configure the Sensu agent with sensu-agent start flags (recommended) or an /etc/sensu/agent.yml file. The Sensu agent requires the --backend-url flag at minimum, but other useful configurations and templates are available.

To change backend address to `/etc/sensu/backend.yml` file, uncomment following lines:
```
backend-url:
  - "ws://localhost:8081"
```
You may need to replace localhost with the hostname or IP address where the Sensu backend is running.
```
# Start sensu-agent using a service manager
service sensu-agent start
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