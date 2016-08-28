## Useful commands:  

tail -F /tmp/output /var/mail/pi

sudo journalctl -f

fuser -v /home/pi/myopenaps.lck

ssh -T git@github.com


## ## How to make a new myopenaps from back up. 

1. Install Openaps  

2. Install git: sudo apt-get install git

3. Install mmeowlink

4. Restore from github: git pull https://github.com/japrobo/myopenaps.git  

5. Add pump.ini file: nano pump.ini      ******_add text stored in lastpass_******

6. Edit crontab: cat crontabbackup, copy crontabbackup into crontab -e, then go to last pass to get ******_NIGHTSCOUT and API_SECRET, and crontab backup file script_****** and add that to the crontab -e

7. echo $PATH and copy that path into crontab -e

8. Edit profile: nano ~/.profile         ******_add text stored in lastpass_******


