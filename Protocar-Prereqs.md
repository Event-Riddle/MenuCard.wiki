[< back](https://github.com/Event-Riddle/MenuCard/wiki)

# Prepare IoT-Client (RaspberryPi Device A)
## Add Device to Watson IoT
To connect you Raspberry Pi with IBM Bluemix you have to set up 

1. Add IBM Bluemix IoT-Gateway
2. Create Devices in IoT-Gateway (virtual instance of your Photon)
-> Save your Device-API-Key!!!! If lost you have to delete and create a device again!

Futher information can be found in this [IBM Tutorial](https://developer.ibm.com/recipes/tutorials/how-to-register-gateways-in-ibm-watson-iot-platform/)

## Install ibmiotf-library
The current library for RPi can downloaded from [here](https://pypi.python.org/pypi/ibmiotf)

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

# Install Arduino-Library in Arduino IDE
There are 2 ways to install libraries in der IDE (IDE 1.6.2 / OSX 10.12.4):

### 1.Library-Manager

- Start Arduino
- Click `Sketch->Include Libraries->Library-Manager`
- Search for necessary library
- Highlight the libary by clicking once
- Optional: Choose the version you want to install
- Click `install`
- Close the library-manager and compile/upload your sketch


### 2.Manually adding a library

- Start Arduino
- Click `Sketch->Include Libraries->add library as zip`
- Search for necessary library (zip or folder) on your local machine
  Note: you are only referencing the library
- Close the library-manager and compile/upload your sketch

# Hardware-Basics
- Electronic-foundations and using a voltagemeter is highly recommanded!!! 
- if setup is modular then all units have to be gounded at a same point (1 same GND for all)
- avoid mixing and handling high-voltages! **RISK OF INJURIES AND DEATHS**