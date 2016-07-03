tail -F /tmp/output
sudo journalctl -f


How to make a new myopenaps from back up. 

1. Install Openaps  

1. Restore from github: git pull https://github.com/japrobo/myopenaps.git  

1. Add pump.ini file: nano pump.ini <text stored in lastpass>

1. Add crontab: cat crontabbackup, copy crontabbackup into crontab -e, then go to last pass to get <NIGHTSCOUT and API_SECRET, and crontab backup file script> and add that to the crontab -e

1. Add profile


