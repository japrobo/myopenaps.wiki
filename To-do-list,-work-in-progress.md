1. update RPi1 from master, then validate that auto backups to master are set
2. figure out the retry-loop function for crontab -

•	* * * * cd /home/pi/myopenaps && ( ps aux | grep -v grep | grep -q 'openaps retry-loop' || openaps retry-loop ) 2>&1 | tee -a /var/log/openaps/loop.log")

* * * * * cd /home/pi/myopenaps && openaps loop &>> /tmp/output

1. Also, WIFI settings.