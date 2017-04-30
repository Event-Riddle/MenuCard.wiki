[< back](https://github.com/Event-Riddle/MenuCard/wiki)

The Protocar is a representation of a smart-car which generate several telemetry-data by measuring different kind of sensors in the chassis and interacts with IBM Bluemix and those services (Figure 1).
Module A continuously sending all telemetry-data to watson iot in a unidirection connection. Module B is representing a failsafe-system which only actively waits in idle-mode for incoming "emergency-commands".
Module A and B doesnt inact with eachother or repectively indipendent to eachother. 
 
![Arch1](https://github.com/Event-Riddle/MenuCard/blob/master/img/arch/arch_z1.png)

Figure 1: Common-Architecture of Riddle

The modules contains sub-ecosystems. For more information read [Hardware-Architecture](Protocar-Architecture)


***
_Author: Öznur Öner (Technical Lead @ Center for Personalized Medicine / UKT-University Hospital Tübingen)_