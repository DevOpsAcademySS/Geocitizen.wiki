1. Why do we need it?
1. Install SonarQube with Docker
1. Install SonarQube with Ansible
1. How to use?


## Why do we need [SonarQube](https://www.sonarqube.org/) code review?
- to write cleaner and safer code
- to find bugs more quickly

SonarQube™ software (previously known as “Sonar”) is an open source project for Continuous Inspection of code quality.

It is distributed under license LGPL v3.1.

#### SonarQube covers the 7 axes of code quality:
- Potential Bugs
- Architecture and Design
- Duplications
- Comments
- Coding rules
- Unit tests
- Complexity

SonarQube can analyze different programming languages using plugins.


## Install SonarQube using Docker
[Install Docker](https://github.com/DevOpsAcademySS/Geocitizen/wiki/Docker-Installation), then:
```
docker volume create --name sonarqube_data
```
```
docker volume create --name sonarqube_logs
```
```
docker volume create --name sonarqube_extensions
```
```
docker run --rm -p 9000:9000 -v sonarqube_extensions:/opt/sonarqube/extensions sonarqube
```
Go to [http://localhost:9000](http://localhost:9000) to view 


## Install SonarQube in Docker using Ansible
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
[SONARQUBE]
ip
```
`main.yml`:
```
---
- name: Install SonarQube in Docker on ubuntu
  hosts: SONARQUBE
  become: yes
  roles:
    - docker
    - sonarqube
```
Then, (optionally) in `roles` directory, run commands:
```
ansible-galaxy init postgresql
ansible-galaxy init tomcat
```
If you do not run these commands then create folders `docker`, `docker/tasks`, `sonarqube`, `sonarqube/tasks`, `sonarqube/vars` manually, or:
```
mkdir roles/docker roles/docker/tasks roles/sonarqube roles/sonarqube/tasks roles/sonarqube/vars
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
`roles/sonarqube/tasks/main.yml`:
```
---
- name: Start SonarQube container
  docker_container:
    image: "{{ sonar_image }}"
    name: sonarqube
    state: started
    detach: yes
    ports:
      - "9000:9000"
```
`roles/sonarqube/vars/main.yml`:
```
---
sonar_image: sonarqube:latest
```


## How to use?
[Images](https://imgur.com/a/S2Se4AW) tutorial
> we are describing Version 9.1 usage here. Next versions` UIs can vary

After ansible playbook finishes, [wait](https://imgur.com/IO0U0Un) until SonarQube [starts](https://imgur.com/YsfAyZz) on [ip:9090](http://localhost:9000). It may take some time (2-5min).

#### Log in
* Log in using [`admin`-`admin`](https://imgur.com/2vM8hgv) creds.
* Ignore the [notification](https://imgur.com/NI2Vnfl) about non-secure passwords and [update](https://imgur.com/qJGKEua) your password (Old Password is `admin`).

#### Create your project
* In [`How do you want to create your project?`](https://imgur.com/jKWlbda) choose [`Manually`](https://imgur.com/TnUbYtB).
* In [`Create a project`](https://imgur.com/OCkytsh), [set up](https://imgur.com/64KWkwG) `Project display name` and `Project key`.

#### Analyze your project:
In [`How do you want to analyze your repository?`](https://imgur.com/dV1ursu) choose [`Locally`](https://imgur.com/WYDYrer). 
* [Provide](https://imgur.com/1NNqGIA) a [token](https://imgur.com/lkjKHN2) and save your token as text somewhere. 
* Press `Continue`. 
* Choose [What option best describes your build?](https://imgur.com/eZxjE9s) and follow the instrunctions.
With `Maven`, get the [command](https://imgur.com/iXVChvu) and run it in your project's folder.

Is my analysis done?
- If your analysis is successful, this page will automatically refresh in a few moments.