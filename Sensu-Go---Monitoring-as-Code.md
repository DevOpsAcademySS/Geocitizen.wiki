### [Ports]
Sensu backends require the following ports:
> port protocol
> 2379 
See the description in [Ports] tables in [Sensu Docs]

# Install Sensu
## Install the Sensu backend
### 1. [Download]
For Ubuntu/Debian (or [else])
```
#Add the Sensu repository
curl -s https://packagecloud.io/install/repositories/sensu/stable/script.deb.sh | sudo bash

# Install the sensu-go-backend package
sudo apt-get install sensu-go-backend
```




[Ports]:      <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#ports>
[Sensu Docs]: <https://docs.sensu.io/>
[Download]:   <https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/#1-download>

