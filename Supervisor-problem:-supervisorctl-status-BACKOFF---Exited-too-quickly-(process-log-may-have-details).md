# If the supervisor returns the **BACKOFF** status with the error **Exited too quickly (process log may have details)**, check the config `supervisord.conf`. 

This problem can occur if the process being started was running a shell script.

* We can find `supervisord.conf` by running `ps aux | grep supervisor`. The output will show the path after the '-c' flag, something like '/etc/supervisor/supervisord.conf'.

* In `supervisord.conf` find the block with the name of the problematic process [program:name_of_process]. In attribute `command=/path/to/your/script.sh` you mast insert commant `'sh '` before path. Somethink like `command=sh /path/to/your/script.sh`.

* After canging config run `sudo supervisorctl reread && sudo supervisorctl reload`.

* If after runing `sudo supervisorctl status` you see the `RUNNING   pid xxxx, uptime x:xx:xx` all is ok!
