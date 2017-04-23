# Riddle Design Notes

Riddle is a microservice architecture which consists out of 6 major components. All components are hosted on [IBM Bluemix](https://www.ibm.com/cloud-computing/bluemix/cloud-servers).

![alt text](images/riddle-design.png "Riddle Design")

## User Interface - "Cuisine" `NodeJS`|`AngularJS`

[Cuisine](Cuisine) is the user interface for Riddle.

## Controller - "Lucullus" `Go`

[Lucullus](lucullus) is the *brain* of `Riddle`. It coordinates the event-handling chain for every Event-Handling component and their configuration.

Lucullus consumes messages from the IBM Watson IoT gateway and passes them to the first event-handling component in the event-handling chain. It waits for all events, that has passed the event-handling chain. Each incomming event triggers then an action in OpenWhisk.

**Components**

- **wiot:** Connects to the Watson IoT service

- **openwhisk:** Triggers actions on OpenWhisk using the OpenWhisk RESTful API

- **honeypotconn:** Connects to the message bus

- **api:** Implements the RESTful API for Lucullus

## API/DataBase - "Riddle-API" `Go`

[Riddle API](riddle-api) is a *no-sql* database with an API on top to provide [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operations for user and comonent data.

## Event-Handling Components

### Filter - "Riddle-Screen" `NodeJS`

[Riddle-Screen](riddle-screen) is an event-filtering component, which provides four modes:

- **Exclude/Match:** Excludes events that matches a specific value
- **Include/Match:** Includes events that matches a specific value
- **Exclude/Range:** Excludes events with a specific value within a specific range
- **Include/Range:** Includes events with a specific value within a specific range

### Correlator - "Riddle-Correlator" `Go`

[Riddle-Correlator](correlator) is an event-correlation component. It passes only those events that hold a specific value for a specific period of time, called *time treshold*. 

## Third-Party Services

### IBM Watson IoT - IoT Gateway

[The Watson IoT platform](https://www.ibm.com/internet-of-things/platform/watson-iot-platform/) is a IoT platform to securly connect, control, and manage IoT devices. The *Riddle* project, makes use of Watson IoT gateway. IoT device needs to be connected to the IoT gateway and publish thier messages to a specific topic. All events will be picked up by `Lucullus`.

### CloudAMQP - Message Bus a.k.a "Honeypot"

[CloudAMQP](https://www.cloudamqp.com/) provides a [RabbitMQ]() cluster as a service. *Riddle* uses CloudAMQP as message bus for the event-handling components (filter, correlator, etc.). Each component has is own message queue.

---

_Author: Julian Skupnjak (Software Engineer @IBM Bluemix)_
