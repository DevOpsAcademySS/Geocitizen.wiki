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

# Install Sensu
## Install the Sensu backend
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
```
To change backend addresso to `/etc/sensu/backend.yml` file, uncomment following lines
```
# Start sensu-backend using a service manager
sudo service sensu-backend start

# Verify that the backend is running
service sensu-backend status
```


[Ports]:               <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#ports>
[Sensu Docs]:          <https://docs.sensu.io/>
[Download]:            <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#1-download>
[Configure and start]: <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#2-configure-and-start>

