# Nexus Repository OSS

1. [What is Nexus?](#wht-i-nxs)
2. [Install](#inst)
3. [Configure](#conf)

Here is [Official Documentation](https://help.sonatype.com/repomanager3).

## What is Nexus? <a name="wht-i-nxs"></a>

---

Nexus is a repository manager. It allows you to proxy, collect, and manage your dependencies.

> Nexus is a repository manager. It allows you to proxy, collect, and manage your dependencies so that you are not constantly juggling a collection of JARs. It makes it easy to distribute your software. Internally, you configure your build to publish artifacts to Nexus and they then become available to other developers. You get the benefits of having your own 'central', and there is no easier way to collaborate [[1]][what-is-nexus].

[Nexus][nexus-doc] manages software "artifacts" required for development. If you develop software, your builds can download dependencies from Nexus and can publish artifacts to Nexus, creating a new way to share artifacts within an organization. While the Central repository has always served as a great convenience for developers, you shouldn't be hitting it directly. You should be proxying Central with Nexus and maintaining your own repositories to ensure stability within your organization. With Nexus, you can completely control access to, and deployment of, every artifact in your organization from a single location.

[what-is-nexus]:https://blog.sonatype.com/2010/04/why-nexus-for-the-non-programmer/
[nexus-doc]:https://guides.sonatype.com/repo3/quick-start-guides/

## Install <a name="inst"></a>

---

You need to install and configure the following external tools for the repository manager:

### Requirements

- [System Requirements](https://help.sonatype.com/repomanager3/installation/system-requirements#SystemRequirements-Java)
- [Java 8 Development Kit (JDK)](https://openjdk.java.net/install/)

Steps:

* Install Java 8.

```sh
sudo apt update -y
sudo apt install -y openjdk-8-jdk wget
```

* Create directory for Nexus OSS.

```sh
sudo mkdir /opt/nexus
sudo cd /opt/nexus
```

* Download, unarchive and rename Nexus OSS from [download](https://help.sonatype.com/repomanager3/download).

```sh
sudo wget https://download.sonatype.com/nexus/3/nexus-3.34.1-01-unix.tar.gz
sudo tar -xvf nexus-3.34.1-01-unix.tar.gz
sudo rm nexus-3.34.1-01-unix.tar.gz
sudo mv nexus-3.34.1-01 nexus
```

* Create user for Nexus OSS and assign home directory for him.

```sh
sudo useradd nexus
sudo chown -R nexus:nexus /opt/nexus/
```

* Create service for Nexus OSS for `systemd`.

```sh
sudo cat > /etc/systemd/system/nexus.service << EOF
[Unit]
Description=nexus service
After=network.target
  
[Service]
Type=forking
LimitNOFILE=65536
ExecStart=/opt/nexus/nexus/bin/nexus start
ExecStop=/opt/nexus/nexus/bin/nexus stop
User=nexus
Restart=on-abort
TimeoutSec=600
  
[Install]
WantedBy=multi-user.target
EOF
```
* Run Nexus OSS as a Service using `systemd`.

```sh
sudo chmod 744 /etc/systemd/system/nexus.service
sudo systemctl daemon-reload
sudo systemctl enable nexus.service
sudo systemctl start nexus.service
```

> **NOTE:** If you have problems you can check log file for more information.
> ```sh
> tail -f /opt/nexus/sonatype-work/nexus3/log/nexus.log
> ```

## Configure <a name="conf"></a>

---

You need to open `port` `8081` for Nexus Repository OSS and for example `port` `8085` for Private Docker Registry.

> - [Repository Management](https://help.sonatype.com/repomanager3/repository-management)
> - [Integration with Jenkins](https://help.sonatype.com/repomanager2/maven-and-other-build-tools/jenkins)
> - [Ansible role for Nexus](https://github.com/ansible-ThoTeam/nexus3-oss)
> - [Ansible Docker Collection](https://docs.ansible.com/ansible/latest/collections/community/docker/index.html)
> - [Best Practices](https://guides.sonatype.com/repo3/technical-guides/nx-bp-proxies/)
> - [Nexus Repository supported Repository/Registry formats documentation](https://help.sonatype.com/repomanager3/formats)