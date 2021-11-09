* Install Docker manually
* Install Docker with Ansible
* Setting Docker command without sudo


## Install Docker manually
from [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04-ru)

```
sudo apt update
```
```
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```
```
sudo apt update
```
```
apt-cache policy docker-ce
```
```
sudo apt install docker-ce
```
```
sudo systemctl status docker
```



## Install Docker with Ansible
[Install Ansible](https://github.com/DevOpsAcademySS/Geocitizen/wiki/Ansible-configuration#install-ansible-on-ubuntu), then write playbook:

`ansible.cfg`:
```
[defaults]
host_key_checking = false
inventory         = ./hosts.txt
private_key_file  = /home/user/.ssh/your_public_rsa
deprecation_warnings = False
```

`hosts.txt`:
```
[DOCKER]
ip
```
`main.yml`:
```
---
- name: Install Docker on ubuntu
  hosts: DOCKER
  become: yes
  roles:
    - docker
```
Then, (optionally) in `roles` directory, run command:
```
ansible-galaxy init docker
```
If you do not run this command then create folders `docker`, `docker/tasks` manually, or:
```
mkdir roles/docker roles/docker/tasks
```
`roles/docker/tasks/main.yml`:
```
---
- name: Install aptitude using apt
  apt:
    name: aptitude
    state: latest
    update_cache: yes
    force_apt_get: yes
- name: Install required system packages
  apt:
    name: "{{ item }}"
    state: latest
    update_cache: yes
  loop:
    [
      "apt-transport-https",
      "ca-certificates",
      "curl",
      "software-properties-common",
      "python3-pip",
      "virtualenv",
      "python3-setuptools",
    ]
```

## Setting Docker command without sudo
[By link](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04-ru#%D0%A8%D0%B0%D0%B3-2-%E2%80%94-%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D1%8B-docker-%D0%B1%D0%B5%D0%B7-sudo-%D0%BD%D0%B5%D0%BE%D0%B1%D1%8F%D0%B7%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE)