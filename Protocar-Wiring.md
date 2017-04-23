[< back](https://github.com/Event-Riddle/MenuCard/wiki)

# Disclaimer:
The following wiring-schemata is a minimal-modulary-setup! The modularity can further reduced by using a D/A-IC and a GPIO-extention which wasn't a part of this documentation.
**No warranty for damages caused by mistakes in the following wiring-schemata!
Mictroelectronic-foundations are highly recommanded before using powered circuits and wiring microcontrollers!!!**

# ad Setup:
We used an extended wiring-setup by building-up a an own breakout-board and patch-field to have the maximum modularity. We also include three different voltage-cicuits (3.3V, 5V, 9V) to avoid shortcuts and damages of the sensor and other components.
**To build up an "big" circuit with all Units you have to use the >>>same<<< GND/Ground. Otherwise all transmissions will fail!!!**

***
# The IoT-Client (Raspberry Pi V3 - Device A)
### protocar/pc_f_devA.fzz
![fritzing1](https://github.com/Event-Riddle/MenuCard/blob/master/img/fritzing/pc_f_devA.png)
Figure 1: IoT-Client (RPi3-Device A) 

***

# The Main-Unit (Arduino Mega 2560)
### protocar/pc_f_mainUnit.fzz
![fritzing2](https://github.com/Event-Riddle/MenuCard/blob/master/img/fritzing/pc_f_mainUnit.png)
Figure 2: Main-Unit (Arduino Mega 2560) 

***

# The RPM-Unit (Arduino Uno V3)
### protocar/pc_f_rpmUnit.fzz
![fritzing3](https://github.com/Event-Riddle/MenuCard/blob/master/img/fritzing/pc_f_rpmUnit.png)
Figure 3: RPM-Unit (Arduino Uno) 

***

# The Triggering-Unit (Arduino Uno V3)

**NOTE: A Multifunction-Shield is used in our setup!!! In our case we used the NAIS Pressure Chip ADP42A23.**

### protocar/pc_f_compUnit.fzz
![fritzing4](https://github.com/Event-Riddle/MenuCard/blob/master/img/fritzing/pc_f_compUnit.png)
Figure 4: Triggering-Unit (Arduino Uno) 

***

# The Stabilization-Unit (Raspberyy Pi 3 - Module B)

### protocar/pc_f_devB.fzz
![fritzing5](https://github.com/Event-Riddle/MenuCard/blob/master/img/fritzing/pc_f_devB.png)
Figure 5: Stablilization-Unit (RPi3-Device B)


***
_Author: Öznur Öner (Technical Lead @ Center for Personalized Medicine / UKT-University Hospital Tübingen)_