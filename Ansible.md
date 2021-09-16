# How to create Ansible playbook for setup application and database

## Install Ansible on Ubuntu
Ubuntu builds are available in a PPA here.

To configure the PPA on your machine and install Ansible, run these commands:
```
$ sudo apt update
$ sudo apt install software-properties-common
$ sudo add-apt-repository --yes --update ppa:ansible/ansible
$ sudo apt install ansible
```
## Write IP in inventory.txt
```
[DB]
Ubuntu  ansible_host={{ ip }} ansible_ssh_user=ubuntu ansible_ssh_private_key_file=~/.ssh/key.pem
[web_server]
CentOS  ansible_host={{ ip }} ansible_ssh_user=ec2-user ansible_ssh_private_key_file=~/.ssh/key.pem
```
## Creat main.yml
Write the following text in main.yml:
```yaml
---
- name: Deploy a web application
  hosts: all
  become: yes

  roles:
    - { role: postgresql, when: ansible_distribution == 'Ubuntu' }
    - { role: tomcat, when: ansible_distribution == 'Amazon' }```
```
## Create role
In `roles` directory, run follow commands:
```
ansible-galaxy init postgresql
ansible-galaxy init tomcat
```
## Ansible PostgreSQL role

* Create tasks for install and configure tomcat server

File `roles/postgresql/tasks/main.yml`:

```yaml
---
# tasks file for tomcat

- name: Install the latest version of java
  yum: name=java-1.8.0-openjdk-devel state=latest

- name: Create group
  group: name=tomcat state=present

- name: Create user
  user: name=tomcat group=tomcat home=/opt/tomcat shell=/bin/false

- name: Unarchive file
  unarchive:
    src: https://www-eu.apache.org/dist/tomcat/tomcat-9/v{{ tomcat_version }}/bin/apache-tomcat-{{ tomcat_version }}.tar.gz
    dest: /opt/tomcat/
    remote_src: True

- name: create a symbolic link
  file: src=/opt/tomcat/apache-tomcat-{{ tomcat_version }} dest=/opt/tomcat/latest state=link

- name: Change file owner
  file: path=/opt/tomcat owner=tomcat group=tomcat recurse=yes

- name: Change permissions
  shell: "sudo sh -c 'chmod +x /opt/tomcat/latest/bin/*.sh'"

- name: Copying file
  copy: src=tomcat.service dest=/etc/systemd/system/

- name: Copying  citizen.war
  copy: src=citizen.war dest=/opt/tomcat/latest/webapps/

- name: Force systemd to reread configs
  ansible.builtin.systemd:
    daemon_reload: yes

- name: Start service tomcat
  ansible.builtin.systemd: name=tomcat state=started enabled=yes

- name: delete line
  lineinfile:
    path: "{{ item }}"
    state: absent
    regexp: '  <Valve className="org.apache.catalina.valves.RemoteAddrValve"'
  with_items:
    - /opt/tomcat/latest/webapps/manager/META-INF/context.xml
    - /opt/tomcat/latest/webapps/host-manager/META-INF/context.xml

- name: delete line
  lineinfile:
    path: "{{ item }}"
    state: absent
    regexp: '         allow'
  with_items:
    - /opt/tomcat/latest/webapps/manager/META-INF/context.xml
    - /opt/tomcat/latest/webapps/host-manager/META-INF/context.xml

- name: Restart service tomcat
  ansible.builtin.systemd: name=tomcat state=restarted enabled=yes
```

File `roles/postgresql/vars/main.yml`:
```yaml
---
# vars file for postgresql

db_user: postgres
db_name: ss_demo_1
db_password: postgres
postgresql_version: 12
```
## Ansible Tomcat role

* Copy `citizen.war` to `roles/tomcat/files/`

* Create tasks for install and configure postgresql server

File `roles/tomcat/tasks/main.yml`:

```yaml
---
# tasks file for postgresql

- name: Install dependencies for PostgreSQL
  apt:
    name: ['bash', 'openssl', 'libssl-dev', 'libssl-doc', "sudo", "acl"]
    update_cache: true
    state: latest

- name: Install PostgreSQL
  apt:
    name: ['postgresql', 'postgresql-contrib', 'libpq-dev', 'python3-psycopg2']
    update_cache: true
    state: present

- name: start postgresql
  service: name=postgresql state=started enabled=yes

- name: Create the database specified in vars
  become_user: postgres
  postgresql_db: name={{ db_name }} template='template0' state=present

- name: Ensure user has access to the new database
  become_user: postgres
  postgresql_user: db={{ db_name }} name={{ db_user }} password={{ db_password }} priv=ALL state=present

- name: Allow md5 connection for the db user
  become_user: postgres
  postgresql_pg_hba:
    dest="/etc/postgresql/{{ postgresql_version }}/main/pg_hba.conf" contype=host databases=all method=md5 users=all create=true source=0.0.0.0

- name: Replace a localhost entry with our own
  lineinfile: path=/etc/postgresql/{{ postgresql_version }}/main/postgresql.conf regexp="#listen_addresses = 'localhost'" line=listen_addresses='*'

- name: restart service postgresql
  service: name=postgresql state=restarted

```
File `roles/tomcat/vars/main.yml`:
```yaml
---
# vars file for tomcat

tomcat_version: 9.0.53
```

File `roles/tomcat/files/tomcat.service`:

```
[Unit]
Description=Tomcat 9 servlet container
After=network.target

[Service]
Type=forking

User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/jre"
Environment="JAVA_OPTS=-Djava.security.egd=file:///dev/urandom"

Environment="CATALINA_BASE=/opt/tomcat/latest"
Environment="CATALINA_HOME=/opt/tomcat/latest"
Environment="CATALINA_PID=/opt/tomcat/latest/temp/tomcat.pid"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC"

ExecStart=/opt/tomcat/latest/bin/startup.sh
ExecStop=/opt/tomcat/latest/bin/shutdown.sh

[Install]
WantedBy=multi-user.target
```

 
To run type: ` ansible-playbook -i inventory.txt main.yml`