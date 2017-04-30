[< back](https://github.com/Event-Riddle/MenuCard/wiki)

# Project Scenario & Use-Case

The Protocar is representing the costumer-side in this project.

Nowadays many cars (customer-product) are smart-powered and offer for example entertainment- and connectivity service to the driver to make driving expericence more comfortable. 

On the one hand these mentioned customer-driven services are selling arguments for many manufactors. On the other hand manufactors like Ford Motor Company provide advanced features to their costumers. Ford-Customers who have compatible smart-cars can manually access to telemetry-data from the Board-Computer / ECU (Electronic Control Unit) of their own car. The optained telemetry-data can be uploaded manually from the Ford-Webside to check the carhealth and arrange a service appointment for the maintenance or repair if necessary.

But what if all telemetry-data would be completely uploaded automatically in realtime and process data only if event- or state criteria are fulfilled? Under consideration of all necessary data processes one of the results for the car-manufactors and customers might be amongst preventive steps of avoiding engine-failures equally a general cost reduction. An other question is if a failsafe-system could avoid or predict failures and injuries (errors?) before happening by stopping the car for example with an autopilot-malfunction (Client) via observer-instance (Server) in case of precaution.

The major-goal in this section is to build up a prototypical vehicle which contains different unit-systems in a modulary-connection to each other. Telemetry-Data will be sent over an iot-interface to the IBM IoT-Gateway-Service. After processing/filtering telemetry-data in Luculus specific actions will be triggered in OpenWisk therefore this actions will triggering specific actions in/on the protocar.

![design](images/szenario.png)
Figure 1:

The Protocar-Main-Unit (=ECU) and the Protocar-Stabilization-Unit are fully indipendent to eachother. While the ECU is continuously connected to the iot-gateway the Stabilization-Unit is awaiting incoming commands in idle-mode.


# Use-Case for Proof of Concept (PoC)
The use-case was defined by triggering a specific action if a abnormal/non-predictable situation happened.
In detail the protocar (Module A) will send continuously telemetry-data to IBM Watson IoT. The telemetry-data contains:
* rpm
* temperature-engine
* temperature-ecu
* temperature-ir_control
* humidity
* position-x
* position-y
* position-z

Our focus was on position-y (gyroscope). The idle-value of position-y is **0**. 
The postion-y will be manipulated by an airbag which was placed under the frontside of the protocar. If the airbag was pumped up the position-y-value increases to ca. **20**. The manipulation of positions-y by "external factors" simulates a non-predictable situation like anomalies/malfunctions i.e. autopilot-systems in smart-cars.

The gateway-filter was set to include all incoming position-y-messages. 
The correlation-filter next correlates all position-y-messages with a value-range 17-22 in a duration of 5 seconds. So if incoming messages contains a value within value- and time-range the the first observed message will be routed to IBM OpenWhisk (OW). In OW a custom-code (cc) will be triggered. 

The cc triggers Module B in the protocar (failsafe-system) which lifts up the rearside of the protocar to stabilize the y-position to **0**. The "stablization" simulates stopping a smartcar (autopilot = malfunction!) externally by vendor/manufactor.  



***
_Author: Öznur Öner (Technical Lead @ Center for Personalized Medicine / UKT-University Hospital Tübingen)_