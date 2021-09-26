# AWX Configuration
*by Mykola Kozak*
### AWX installation(new version)
[Install AWX-operator on Ubuntu 20 using Minikube](https://gist.github.com/dmccuk/93db22e9b30d1963b8fca0de96fc82f0)

### AWX installation(old version)
[Install AWX using Docker](https://www.youtube.com/watch?v=eZHk5VApyXE)

I installed the new verison of AWX
    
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

