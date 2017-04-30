[< back](https://github.com/Event-Riddle/MenuCard/wiki)

# 1. Prepare IoT-Client (RaspberryPi Device A)
## Add Device to Watson IoT
To connect you Raspberry Pi with IBM Bluemix you have to set up 

1. Add IBM Bluemix IoT-Gateway
2. Create Devices in IoT-Gateway (virtual instance of your Raspberry Pi)
-> Save your Device-API-Key!!!! If lost you have to delete and create a device again!

Futher information can be found in this [IBM Tutorial](https://developer.ibm.com/recipes/tutorials/how-to-register-gateways-in-ibm-watson-iot-platform/)

## 1.1 Install ibmiotf-library
The current library for RPi can downloaded from [here](https://pypi.python.org/pypi/ibmiotf)

## 1.2 Add iot-credentials on local-machine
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

# 2. Install Arduino-Library in Arduino IDE
There are 2 ways to install libraries in der IDE (IDE 1.6.2 / OSX 10.12.4):

### 2.1. Library-Manager

- Start Arduino
- Click `Sketch->Include Libraries->Library-Manager`
- Search for necessary library
- Highlight the libary by clicking once
- Optional: Choose the version you want to install
- Click `install`
- Close the library-manager and compile/upload your sketch


### 2.2. Manually adding a library

- Start Arduino
- Click `Sketch->Include Libraries->add library as zip`
- Search for necessary library (zip or folder) on your local machine
  Note: you are only referencing the library
- Close the library-manager and compile/upload your sketch

# 3. Webserver (Raspberry Pi 3 - Device B)
## 3.1 Install Apache-Tomcat
A detailed tutorial to install Apache can be found [here](https://www.stewright.me/2012/09/tutorial-install-apache-php-and-mysql-on-raspberry-pi/)

To restart Apache Tomcat use
`/etc/init.d/apache2 restart`

## 3.2 Install dynamic dns
You can use your favorite ddns-service to achieve external access to your webserver.

Hint: 
If you wanna use your ddns-ready isp-router to update your ip then you can skip this step. Make sure that your NAT is forwarding to the right RPi-Port!

We used ddns-service from [no-ip.com](http://www.noip.com/support/knowledgebase/install-ip-duc-onto-raspberry-pi/)
- Sign up/in at no-ip.com
- click on `manage hosts`
- add a hostname
- return to your local machine
- open terminal and type `sudo /usr/local/bin/noip2`
- enter your credentials and set the update-interval-time for your ip
 
## 3.3 Optional: NAT/Portforwarding
The socket must be reachable from internet. To achieve this the NAT-rules must be setted on the isp-router.
There are to many different types of isp-router to explain the right step.

### Fritz-Box 7580
1. login to fritz.box with your credentials
2. navigate to `Internet->Access->Portforwading->add device`
3. enter your local information (IP, Port etc.)
4. save and logout


# 4. Hardware-Basics
- Electronic-foundations and using a voltagemeter is highly recommanded!!! 
- if setup is modular then all units have to be gounded at a same point (1 same GND for all)
- avoid mixing and handling high-voltages! **RISK OF INJURIES AND DEATHS**


***
_Author: Öznur Öner (Technical Lead @ Center for Personalized Medicine / UKT-University Hospital Tübingen)_