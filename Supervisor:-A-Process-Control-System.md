# Short about:

**Supervisor** is a client/server system that allows its users to monitor and control a number of processes on UNIX-like operating systems.
The supervisor can run a script or binary as a process.

It shares some of the same goals of programs like launchd, daemontools, and runit. Unlike some of these programs, it is not meant to be run as a substitute for init as “process id 1”. Instead it is meant to be used to control processes related to a project or a customer, and is meant to start like any other program at boot time.

# [Instalation.](http://supervisord.org/installing.html#installing)

# Creating a Configuration File
Once the Supervisor installation has completed, run `echo_supervisord_conf > /etc/supervisord.conf`, this command will add config template.  **This won’t work if you do not have root access.** If you don’t have root access, or you’d rather not put the `supervisord.conf` file in `/etc/supervisord.conf`, you can place it in the current directory (`echo_supervisord_conf > supervisord.conf`) and start **supervisord** with the `-c` flag in order to specify the configuration file location.

Once you have a configuration file on your filesystem, you can begin modifying it to your liking. 

# Add program to **supervisor**.

The program section will define a program that is run and managed when you invoke the supervisord command. To add a program, you’ll need to edit the `supervisord.conf` file.
Add section `[program:foo]` and below `command=/path/to/your/program`

The program section will define a program that is run and managed when you invoke the supervisord command. To add a program, you’ll need to edit the supervisord.conf file.
After modifying configuration file you need to restart **supervisord**
Serch **pid** with commant: `ps aux | grep supervisor`, then `sudo kill -HUP PID_NUMBER`, to restart **supervisord**.
Or usise **supervisorctl** `sudo supervisorctl reread`. To see the status: `sudo supervisorctl status`.

