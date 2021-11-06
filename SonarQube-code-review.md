1. Why do we need it?
1. Install SonarQube with Docker
1. Install SonarQube with Ansible

## Why do we need [SonarQube](https://www.sonarqube.org/) code review?
- to write cleaner and safer code
- to find bugs more quickly

SonarQube™ software (previously known as “Sonar”) is an open source project for Continuous Inspection of code quality

It is distributed under license LGPL v3. 1

SonarQube covers the 7 axes of code quality:
- Potential Bugs
- Architecture and Design
- Duplications
- Comments
- Coding rules
- Unit tests
- Complexity



## Install SonarQube with Docker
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

## Install SonarQube with Ansible