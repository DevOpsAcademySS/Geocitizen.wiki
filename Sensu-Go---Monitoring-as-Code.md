# Install Sensu
## Install the Sensu backend
### 1. Download
For Ubuntu/Debian
```
#Add the Sensu repository
curl -s https://packagecloud.io/install/repositories/sensu/stable/script.deb.sh | sudo bash

# Install the sensu-go-backend package
sudo apt-get install sensu-go-backend
```
See [here](https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#1-download) to Download the Sensu backend for other platforms.