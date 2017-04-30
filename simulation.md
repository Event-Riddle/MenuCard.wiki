[< back](https://github.com/Event-Riddle/MenuCard/wiki)

# Basic Simulation: Event-Based Action-Triggering 
with Talend Open Simulation for Data-Integration (DI)

Talend Open Studio for DI was the first "playground" to simulate and visualize random data to get a feeling how to build up the architecture, pipe, logic, filter, action-triggering, monitoring and resulting.

![simulation1](https://github.com/Event-Riddle/MenuCard/blob/master/img/sim/talendDI.png)
Figure1: Simulation with Talend Open Studio for DI

In the simulation 3000 messages with random values (0, 50, 100) which were sended to an endpoint (representing IBM OpenWhisk) in 10 iterations á 300 messages. The first filter included all values = 50. The second-filter (correlator) counted the amount of messages a triggers a warning (amount 3-5) or an alert (6-300). Warning/Alert was representing a performed-action.

[Talend Open Studio for Data-Integration...](https://www.talend.com/download/talend-open-studio/#t4)




## Simulation with NodeRed

After setting up the Watson IoT

![simulation2](https://github.com/Event-Riddle/MenuCard/blob/master/img/sim/nodeRed.png)
Figure2: Simulation with NodeRed


[IBM Tutorial](https://developer.ibm.com/recipes/tutorials/getting-started-with-watson-iot-platform-using-node-red/)




***
_Author: Öznur Öner (Technical Lead @ Center for Personalized Medicine / UKT-University Hospital Tübingen)_