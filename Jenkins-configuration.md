## 1. Install Java:
First of all for work Jenkins must be installed Java, if not installed `sudo apt/yum install openjdk-11-jdk` (Ubuntu); `sudo yum install epel-release java-11-openjdk-devel`(Centos) .
## 2. Install Jenkins:
[Official tutorial: Install Jenkins on Linux (Ubuntu, CentOS, etc.)](https://www.jenkins.io/doc/book/installing/linux/#linux)

## Debian/Ubuntu

Long Term Support release

`wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -`

`sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > \
    /etc/apt/sources.list.d/jenkins.list'`

`sudo apt update`

`sudo apt install jenkins`


## Red Hat / CentOS

Long Term Support release

`sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/redhat-stable/jenkins.repo`

`sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key`

`sudo yum upgrade`

`sudo yum install jenkins`

## Start Jenkins
Register the Jenkins service with the command:

`sudo systemctl daemon-reload`
You can start the Jenkins service with the command:

`sudo systemctl start jenkins`
You can check the status of the Jenkins service using the command:

`sudo systemctl status jenkins`
If everything has been set up correctly, you should see an output like this:

>     jenkins.service - LSB: Start Jenkins at boot time
>     Loaded: loaded (/etc/init.d/jenkins; generated)
>     Active: active (exited) since Thu 2021-09-16 16:09:24 EEST; 7h ago
>       Docs: man:systemd-sysv-generator(8)
>      Tasks: 0 (limit: 19010)
>     Memory: 0B
>     CGroup: /system.slice/jenkins.service

If you have a firewall installed, you must add Jenkins as an exception. You must change YOURPORT in the script below to the port you want to use. Port 8080 is the most common.


## 3. Unlocking Jenkins
When you first access a new Jenkins instance, you are asked to unlock it using an automatically-generated password.

* Browse to http://localhost:8080 (or whichever port you configured for Jenkins when installing it) and wait until the Unlock Jenkins page 
appears.
![Unlocking Jenkins](https://www.jenkins.io/doc/book/resources/tutorials/setup-jenkins-01-unlock-jenkins-page.jpg)

Unlock Jenkins page

* From the Jenkins console log output, copy the automatically-generated alphanumeric password (between the 2 sets of asterisks).
![Jenkins console log output](https://www.jenkins.io/doc/book/resources/tutorials/setup-jenkins-02-copying-initial-admin-password.png)

>Note:
>The command: `sudo cat /var/lib/jenkins/secrets/initialAdminPassword` will print the password at console.
>

On the Unlock Jenkins page, paste this password into the Administrator password field and click Continue.

>Notes:
>The Jenkins console log indicates the location (in the Jenkins home directory) where this password can also be obtained. This password must >be entered in the setup wizard on new Jenkins installations before you can access Jenkins’s main UI. This password also serves as the >default admininstrator account’s password (with username "admin") if you happen to skip the subsequent user-creation step in the setup >wizard.


## 4. Customizing Jenkins with plugins

Click one of the two options shown:

    1) Install suggested plugins - to install the recommended set of plugins, which are based on most common use cases.

    2) Select plugins to install - to choose which set of plugins to initially install. When you first access the plugin selection page, the 
       suggested plugins are selected by default.

> The best solution would be choose Install suggested plugins

## 5. Creating the first administrator user

When the Create First Admin User page appears, specify the details for your administrator user in the respective fields and click Save and Finish.
### For example: admin / admin

When the Jenkins is ready page appears, click Start using Jenkins.

> Notes:
> This page may indicate Jenkins is almost ready! instead and if so, click Restart.
> If the page does not automatically refresh after a minute, use your web browser to refresh the page manually.
> If required, log in to Jenkins with the credentials of the user you just created and you are ready to start using Jenkins!

### Plugins needed for deploy Geocitizen:

* For connect to AWS via IAM user with access key and secret access key: CloudBees AWS Credentials Plugin

[How to Integrate Jenkins With AWS](https://www.youtube.com/watch?v=iiF2iQV-3eM&ab_channel=CloudBeesTV)

* For work with Terraform: Terraform Plugin

[How to run terraform from Jenkins ? | Jenkins pipeline and Terraform integration | terraform CI/CD](https://www.youtube.com/watch?v=5jwYGCAr_pw&ab_channel=JavaHomeCloud)

For install plugins manually :  Manage Jenkins > Manage Plugins & click on the bookmark **available**

* Pipeline Plugin

    https://plugins.jenkins.io/workflow-aggregator/ 

* Git Plugin
    
    https://plugins.jenkins.io/git/

* Maven Plugin

    https://plugins.jenkins.io/maven-plugin/

* Copy Artifact

    https://plugins.jenkins.io/copyartifact/

* Locale Plugin

    https://plugins.jenkins.io/locale/

* SSH Build Agents Plugin

    https://plugins.jenkins.io/ssh-slaves/

* Credentials Binding Plugin

    https://plugins.jenkins.io/credentials-binding/

## 6. Adding agents.
* First, install `SSH Build Agents` Plugin, so you could connect to your agents using SSH.

* Add credential for your agent. Choose `SSH Username with private key` kind. Add username of your agent(AWS instance or VM) and SSH private key.

* Now go to `Build Executor Status`, you can see it in bottom left. Now you can see all your agents. To add new agent press `New Node` on the left.

    ![Add new node](https://imgur.com/eCB1fSr.png)

* Specify name for your new node(agent) and choose `Permanent Agent`, or you can copy, if you already have agents.
    ![new node](https://imgur.com/zrRazWF.png)

* Choose number of executores (do not choose more than your agent has cores.) You can leave `Usage` by default.
    ![](https://imgur.com/uVSgmoJ.png)

* `Launch method` choose `Launch agents via SSH`. In the `Host`, specify your agent's public IP or DNS name. Choose credentials, that you made before(in the previous steps). Choose `Manually trusted key Verification Strategy`. `Availability` keep by default. And press `Save` in the bottom.
    ![](https://imgur.com/L6esay7.png)

* In the bottom left you should see your new agent. Click on it and Relaunch.
    ![](https://imgur.com/QJmzIgI.png)