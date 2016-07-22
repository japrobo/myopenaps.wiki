1. Fix meal
openaps use meal shell JSON "monitor/meal.json monitor/pumphistory.json settings/profile.json monitor/clock.json"

2. openaps alias add preflight ‘! bash -c "openaps wait-for-silence && rm -f monitor/clock.json && openaps report invoke monitor/clock.json >/dev/null 2>/dev/null && grep -q T monitor/clock.json && echo PREFLIGHT OK || (openaps mmtune || sudo oref0-reset-usb; echo PREFLIGHT FAIL; exit 1 )"’

1. Also, WIFI settings.

3. Remove tracked files

# List git-ignored files
$ git ls-files . --ignored --exclude-standard --others

# List untracked files
$ git ls-files . --exclude-standard --others

openaps report add monitor/upload-status.json JSON ns-status shell "monitor/clock-zoned.json monitor/iob.json enact/suggested.json enact/enacted.json monitor/battery.json monitor/reservoir.json monitor/status.json"


openaps use ns shell status monitor/clock-zoned.json monitor/iob.json enact/suggested.json enact/enacted.json monitor/battery.json monitor/reservoir.json monitor/status.json

openaps use ns-status shell JSON monitor/clock-zoned.json monitor/iob.json enact/suggested.json enact/enacted.json monitor/battery.json monitor/reservoir.json monitor/status.json

[report "monitor/upload-status.json"]
suggested = enact/suggested.json
status = monitor/status.json
use = shell
reservoir = monitor/reservoir.json
reporter = JSON
battery = monitor/battery.json
clock = monitor/clock-zoned.json
json_default = True
device = ns-status
remainder = 
iob = monitor/iob.json
enacted = enact/enacted.json

[report "monitor/upload-status.json"]
oper = status
use = shell
reporter = JSON
json_default = True
device = ns
remainder = monitor/clock-zoned.json monitor/iob.json enact/suggested.json enact/enacted.json monitor/battery.json monitor/reservoir.json monitor/status.json

git update-index --assume-unchanged path/to/file

pi@raspberrypi2:~/myopenaps $ git ls-files . --exclude-standard --others
monitor/glucose.json
pi@raspberrypi2:~/myopenaps $ git update-index --assume-unchanged monitor
fatal: Unable to mark file monitor
pi@raspberrypi2:~/myopenaps $ git update-index --assume-unchanged monitor/
Ignoring path monitor/
pi@raspberrypi2:~/myopenaps $ git update-index --assume-unchanged enact/
Ignoring path enact/
pi@raspberrypi2:~/myopenaps $ git update-index --assume-unchanged nightscout/
Ignoring path nightscout/
pi@raspberrypi2:~/myopenaps $ git update-index --assume-unchanged settings/