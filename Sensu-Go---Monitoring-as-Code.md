# Install Sensu
This installation guide describes how to install the Sensu backend, Sensu agent, and sensuctl command line tool.
## [Architecture overview](https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#architecture-overview)

_Sensu_ works differently from other monitoring and observability solutions. Instead of provisioning each device, server, container, or sidecar you want to monitor, you install the Sensu agent on each infrastructure component.

_Sensu agents_ are lightweight clients that run on the infrastructure components you want to monitor. Agents are responsible for creating status and metric events to send to the Sensu backend event pipeline. Agents automatically register with Sensu as entities when you start them up and connect to the Sensu backend with no need for further provisioning. You only need to specify the IP address for the Sensu backend server — you do not need to list the components to monitor in the backend.

The _Sensu backend_ is powered by an an embedded transport and [etcd](https://etcd.io/) datastore. The backend sends specific checks for each agent to execute according to the [subscriptions](https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-schedule/checks/#subscriptions) you define in the agent configuration. Sensu automatically downloads the files needed to run the checks from an asset repository like [Bonsai](https://bonsai.sensu.io/) or a local repo and schedules the checks on each agent. The agents execute the checks the backend sends to their subscriptions and send the resulting status and metric events to the backend event pipeline, which gives you flexible, automated workflows to route these events.

Sensu architecture diagram
The Sensu backend keeps track of all self-registered agents. If the backend loses a keepalive signal from any of the agents, it flags the agent and generates an event. You can configure your instance so that when an agent (for example, a server) shuts down gracefully, the agent automatically de-registers from the backend and does not generate an alert.

Sensu backends require persistent storage for their embedded database, disk space for local asset caching, and several exposed ports. Agents that use Sensu [dynamic runtime assets](https://docs.sensu.io/sensu-go/latest/plugins/assets/) require some disk space for a local cache.

For more information, read [Secure Sensu](https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/secure-sensu/). Read [deployment architecture](https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/deployment-architecture/) and [hardware requirements](https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/hardware-requirements/) for deployment recommendations.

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
Also you can [Install] or [Download](https://sensu.io/downloads) it for other platforms.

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

## Install Sensu agents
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

# [Monitor server resources with checks]
We create a check to monitor CPU usage
## Register dynamic runtime assets
To register the Sensu CPU usage check dynamic runtime asset, sensu/check-cpu-usage:0.2.2, run:
```
sensuctl asset add sensu/check-cpu-usage:0.2.2 -r check-cpu-usage
```
This example uses the `-r` (rename) flag to specify a shorter name for the dynamic runtime asset: `check-cpu-usage`.

Then, use this command to register the nagiosfoundation check plugin collection, which you’ll use later for your webserver check:
```
sensuctl asset add ncr-devops-platform/nagiosfoundation:0.5.2 -r nagiosfoundation
```
To confirm that both dynamic runtime assets are ready to use, run:
```
sensuctl asset list
```
## Configure entity subscriptions
To add the system and webserver subscriptions to the entity the Sensu agent is observing, first find your agent entity name:
```
sensuctl entity list
```
The ID is the name of your entity.

Replace <entity_name> with the name of your agent entity in the following sensuctl command. Run:
```
sensuctl entity update <entity_name>
```
* For `Entity Class`, press enter.
* For `Subscriptions`, type `system,webserver` and press enter.

## Create a check to monitor a server
Now that the dynamic runtime assets are registered, create a check named check_cpu that runs the command check-cpu-usage -w 75 -c 90 with the check-cpu-usage dynamic runtime asset at an interval of 60 seconds for all entities subscribed to the system subscription. This check generates a warning event (-w) when CPU usage reaches 75% and a critical alert (-c) at 90%.
```
sensuctl check create check_cpu \
--command 'check-cpu-usage -w 75 -c 90' \
--interval 60 \
--subscriptions system \
--runtime-assets check-cpu-usage
```
To view the complete resource definition for check_cpu, run:
```
sensuctl check info check_cpu --format yaml
```
## Validate the CPU check
It might take a few moments after you create the check for the check to be scheduled on the entity and the event to return to Sensu backend. Use sensuctl to view the event data and confirm that Sensu is monitoring CPU usage:
```
sensuctl event list
```
The response should list the `check_cpu check`, returning an OK status (`0`)




# [Send Slack alerts based on your check]

# [Reduce alert fatigue]







[Ports]:               <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#ports>
[Sensu Docs]:          <https://docs.sensu.io/>
[Install]:             <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#1-download>
[Configure and start]: <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#2-configure-and-start>
[Initialize]:          <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#3-initialize>
[Install sensuctl]:    <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#install-sensuctl>
[Monitor server resources with checks]: <https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-schedule/monitor-server-resources/>
[Send Slack alerts based on your check]: <https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-process/send-slack-alerts/>
[Reduce alert fatigue]: <https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-filter/reduce-alert-fatigue/>