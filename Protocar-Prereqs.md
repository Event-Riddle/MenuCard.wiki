[< back](https://github.com/Event-Riddle/MenuCard/wiki)

# Prepare IoT-Client (RaspberryPi Device A)
## Install ibmiotf-library
## Add iot-credentials on local-machine

You have to add your connection-settings from watson iot to your machine. Open your favorite editor (vim, nano etc.) and create a cfg-file in a path you like.

device.cfg
```
[application]
org=y1iv4w
domain=internetofthings.ibmcloud.com
id=b827ebd637ff
type=raspberrypi
auth-method=apikey
auth-key=<your key>
auth-token=<your token>
```

Note: If you lose your token you **must** generate a new token in watson iot. No, there is no way to optain the old token from watson iot ;)