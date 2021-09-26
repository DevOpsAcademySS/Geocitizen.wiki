# AWX Configuration
*by Mykola Kozak*

## [AWX github repository](https://github.com/ansible/awx)
### AWX installation(new version)
[Official Github repository of AWX Operator](https://github.com/ansible/awx-operator)

[Install AWX-operator on Ubuntu 20 using Minikube](https://gist.github.com/dmccuk/93db22e9b30d1963b8fca0de96fc82f0)

### AWX installation(old version)
[Official Github guide](https://github.com/ansible/awx/blob/17.0.1/INSTALL.md)

[Install AWX using Docker](https://www.youtube.com/watch?v=eZHk5VApyXE)

I installed the latest verison of AWX
    
![](https://imgur.com/UNcPa78.png)

## Interface
AWX interface is really user frienly and easy to navigate.

* To add users you click `Users` on the left under `Access`
    ![](https://imgur.com/5wg1e8N.png)

* Add organization
    ![](https://imgur.com/xfwBaE9.png)

* You can also add teams
    ![](https://imgur.com/TCCrRpV.png)

* Also you need to add credentials for SCM and hosts.
    ![](https://imgur.com/yb6oUOl.png)

## To run playbook
### Preparation
* You need to add hosts, that will be configured by playbooks.
    ![](https://imgur.com/fdAxdGC.png)

* Also you need to add inventory and add hosts, that you created before.
    ![](https://imgur.com/95eZwB8.png)

* Now you need to specify your repository with playbooks using Git, or you can store playbooks locally but you need to specify the path to the playbooks directory.

    ![](https://imgur.com/uBUzYpD.png)

* After specifying your repository/directory of playbooks you need to create template and choose playbook to run.
    ![](https://imgur.com/YO1yZPT.png)

### Execution

Now you can run templates, you created, by pressing *Rocket* button, on the right of template.
    ![](https://i.imgur.com/rhnlBwD.png)

Every templates, which are executing, are called *Jobs*. You can check them here:
    ![](https://imgur.com/fPqmQRx.png)

Also you can schedule your jobs
    ![](https://imgur.com/besSKh1.png)

Every job, you are running shows on *Dashboard* and you can see statistics, of your jobs
    ![](https://imgur.com/bDdcGRF.png)

Also you can check the logs of AWX
    ![](https://imgur.com/6OcgASJ.png)
    Here, you can see every change, everything that users done in AWX.

# Executing AWX jobs with Jenkins

## Installing and configuring Ansible Tower Plugin
*   First you need to install [Ansible Tower Plugin](https://plugins.jenkins.io/ansible-tower/)
* After Jenkins restart you need to add your Ansible Tower. Go to `Manage Jenkins > Configure System` and find `Ansible Tower`
![](https://imgur.com/9onOgsh.png)

* Create name for your Tower, add url to your AWX and add credentials (using credentials manager, add user name and password for AWX)

## Creating Ansible Tower pipeline
Now you need to create pipeline for Ansible Tower job. You can generate Ansible Tower command by using Pipeline Syntax:
    ![](https://imgur.com/vB96CbH.png)

After choosing everything you need you will get something like that (example):
    ```
    ansibleTower credential: 'aws-cred', inventory: 'geocitizen', jobTemplate: 'amazon_conf', jobType: 'run', removeColor: true, throwExceptionWhenFail: true, towerCredentialsId: 'awx-cred', towerServer: 'DevOpsSS-AWX'
    ```

This you can add to your pipeline to the `steps` and try to run your Jenkins job.