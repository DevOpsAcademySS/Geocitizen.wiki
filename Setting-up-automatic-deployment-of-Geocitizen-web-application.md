1. [Why do we need to automate the deployment?](#why-we-need)
2. How we do it manually


## Why do we need that? <a name="why-we-need"></a>
- To deploy the site quickly
  - that can be useful in case of it`s fail. we can deploy it again using source code quickly and simply.
  - to make sure there are no mistakes in the settings. having adjusted one pipeline we do not need to create or follow the instructions many times

Firstly, we need to 
## Find out how to deploy site manually.
To do that, we can ask its developers or look for reference on it.

There is an instruction in its repository`s [readme] (the reference is also copied to end of the runbook).

We recommend you to deploy the application on a virtual server.

To deploy a virtual server on your own computer, you can use VirtualBox or other tool.

If you want do deploy a virtual machine in cloud, use [AWS] or [GCP], etc.

We used [GCP].

#

In order not to check code manually deploying the project on your own computer, you can...

## Check the code using code review
We used [sonarqube](https://github.com/DevOpsAcademySS/Geocitizen/wiki/SonarQube-code-review), for example.

It builds the project and does code overview.

It analyses code and views Bugs, Vulnerabilities, Reviews Hotspots, Code Smells, Coverage, Duplications and counts Lines graphically and percentagely.

How to know ["What option best describes your build?"](https://imgur.com/0FqmqFc)?
- ask developers
- see reference
> In the first row of reference (showed above), in system requirements list, we see maven. so we can choose maven
- see code
> There we found a file named pom.xml (POM stands for "Project Object Model". It is an XML representation of a Maven project held in a file named pom.xml), so click "Maven"

1) To test, clone app`s repo on your machine (in our case, it is ubuntu server on GCP):
```
git clone https://github.com/nromanen/Ch-058.git; cd Ch-058
```
result if success: https://imgur.com/bLdywNL

2) Then, execute the Scanner for Maven. You will be given a command (like this: https://imgur.com/98XuZqg) to run in your project's folder.
If there is nothing installed on the server, you`ll be notified that maven is not installed. the result can be like: https://imgur.com/eTZ2Q6M




#
then, if there are no bugs, we can try to
## Automate the deployment

to do that, we automate:
- web and database servers deployment (using [Terraform] instructions)
- site deployment on servers (using [Ansible] playbooks)
- both deployments (using [Jenkins] pipelines)
#



[AWS]: <https://docs.aws.amazon.com/efs/latest/ug/gs-step-one-create-ec2-resources.html>
[GCP]: <https://cloud.google.com/compute/docs/instances/create-start-instance>
[Terraform]: <https://github.com/DevOpsAcademySS/Geocitizen/wiki/Terraform-configuration>
[Ansible]: <https://github.com/DevOpsAcademySS/Geocitizen/wiki/Ansible-configuration>
[Jenkins]: <https://github.com/DevOpsAcademySS/Geocitizen/wiki/Jenkins-configuration>
[readme]: <https://github.com/DevOpsAcademySS/Geocitizen#readme>


> ___build and deploy (ubuntu16, git2, maven3, tomcat9)___
> 1) `git clone https://github.com/nromanen/Ch-058.git; cd Ch-058`
> 1) in config file [`~/Ch-058/src/main/resources/application.properties`](https://git.io/vA4Sw)
> 	you might want to edit following properties
>	 * [`front.url`](https://git.io/vARyB) - front url
>	 * [`db.url`](https://git.io/vARyu) - db uri (__db must be created manually__)
>	 * [`db.username`](https://git.io/vARyo) & [`db.password`](https://git.io/vARyK) - db credentials
> 1) `mvn install && mv target/citizen.war /usr/share/tomcat9/webapps/ && /usr/share/tomcat9/bin/startup.sh`
> 1) e.g. <http://localhost:8080/citizen/>
>
> # 
>
> if you want to make changes to frontend 
> you have to cd to `~/Ch-058/front-end` dir and run `npm run dev` after successful execution you'll see url.
> to generate the production build you have to
>  - replace url with tomcat's url (e.g. `'http://localhost:8080/citizen'`) in [`~/Ch-058/front-end/src/main.js`](git.io/vA49U)
>  - run `npm run build`, move all files from `~/Ch-058/front-end/dist` to `~/Ch-058/src/main/webapp`
>  - in [`~/Ch-058/src/main/webapp/index.html`](https://git.io/vAR9l) put dots (ha-ha) on lines
>     * after [`<link href=`](https://git.io/vARrw) 
>     * after [`<script type=text/javascript src=`](https://git.io/vARr5)          
> - then repeat 3rd step of `build and deploy`  
> 
> # 