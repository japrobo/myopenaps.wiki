tail -F /tmp/output
sudo journalctl -f


How to make a new myopenaps from back up. 

1. Install Openaps  

2. Restore from github: git pull https://github.com/japrobo/myopenaps.git  

3. Add pump.ini file: nano pump.ini <add text stored in lastpass>

4. Edit crontab: cat crontabbackup, copy crontabbackup into crontab -e, then go to last pass to get <NIGHTSCOUT and API_SECRET, and crontab backup file script> and add that to the crontab -e

5. Edit profile: nano ~/.profile <add text stored in lastpass>


