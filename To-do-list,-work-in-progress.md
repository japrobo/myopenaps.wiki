•	* * * * cd /home/pi/myopenaps && ( ps aux | grep -v grep | grep -q 'openaps retry-loop' || openaps retry-loop ) 2>&1 | tee -a /var/log/openaps/loop.log")

* * * * * cd /home/pi/myopenaps && openaps loop &>> /tmp/output


Also, WIFI settings.