
     pi@raspberrypi:~/myopenaps $ sudo bash
     root@raspberrypi:/home/pi/myopenaps# wpa_passphrase "iPhone" "f2ornaqeifra" >> /etc/wpa_supplicant/wpa_supplicant.conf
     root@raspberrypi:/home/pi/myopenaps# wpa_passphrase "probosmith" "Henzach1" >> /etc/wpa_supplicant/wpa_supplicant.conf
     root@raspberrypi:/home/pi/myopenaps# wpa_passphrase "Andy's iPhone" "1resnt79dfrij" >> /etc/wpa_supplicant/wpa_supplicant.conf
     root@raspberrypi:/home/pi/myopenaps# wpa_passphrase "katiebug" "US53310761" >> /etc/wpa_supplicant/wpa_supplicant.conf
     root@raspberrypi:/home/pi/myopenaps# sudo nano /etc/network/interfaces
     root@raspberrypi:/home/pi/myopenaps# 





Type sudo bash and hit enter

Input wpa_passphrase "<my_SSID_hotspot>" "<my_hotspot_password>" >> /etc/wpa_supplicant/wpa_supplicant.conf and hit enter (where <my_SSID_hotspot> is the name of your phone’s hotspot and <my_hotspot_password> is the password).

(It should look like: wpa_passphrase "OpenAPS hotspot" "123loveOpenAPS4ever" >> /etc/wpa_supplicant/wpa_supplicant.conf)

Input your home wifi next: wpa_passphrase "<my_SSID_home>" "<my_home_network_password>" >> /etc/wpa_supplicant/wpa_supplicant.conf (and hit enter)

You will also want to edit /etc/network/interfaces to change the following line from iface wlan0 inet manual to iface wlan0 inet dhcp

To accomplish this input sudo nano /etc/network/interfaces and change manual to dhcp on the line that has iface wlan0 inet

Type exit to leave the root user