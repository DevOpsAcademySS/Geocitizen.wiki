# Short about:

**Supervisor** is a client/server system that allows its users to monitor and control a number of processes on UNIX-like operating systems.
The supervisor can run a script or binary as a process.

It shares some of the same goals of programs like launchd, daemontools, and runit. Unlike some of these programs, it is not meant to be run as a substitute for init as “process id 1”. Instead it is meant to be used to control processes related to a project or a customer, and is meant to start like any other program at boot time.

# Installing a Distribution Package.

For Debian|Ubuntu `sudo apt install supervisor` or for RedHat|Centos `sudo yum install supervisor`.

Config will be created automatically: /etc/supervisor/supervisord.conf
 
Or see official documentation: [install](http://supervisord.org/installing.html#installing-to-a-system-with-internet-access)

# Add program to **supervisor**.

The program section will define a program that is run and managed when you invoke the supervisord command. To add a program, you’ll need to edit the `supervisord.conf` file.
Add section `[program:foo]` and below `command=/path/to/your/program`.

For logging stdout in file add below `stdout_logfile=/home/kbob/Desktop/ping.log`.

For logging stderr in file add below `stderr_logfile=/home/kbob/Desktop/ping_err.log`.

To limit log size : `stdout_logfile_maxbytes=50KB`.


After modifying configuration file you need to restart **supervisord**
Serch **pid** with commant: `ps aux | grep supervisor`, then `sudo kill -HUP PID_NUMBER`, to restart **supervisord**.
Or use **supervisorctl** `sudo supervisorctl reread && sudo supervisorctl reload`. 

To see the status: `sudo supervisorctl status`.

Restart proces: `sudo supervisorctl restart PROCESS_NAME`, or restart all processes `sudo supervisorctl restart all`.

