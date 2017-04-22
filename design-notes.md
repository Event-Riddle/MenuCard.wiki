# Riddle Design Notes

Riddle is a microservice architecture which consists out of 6 major components. All components are hosted on IBM Bluemix.

![alt text](images/riddle-design.png "Riddle Design")

## Cuisine - UI

Cuisine is the user interface for Riddle and is written with AngularJS and NodeJS.

## Lucullus - Control Unit

Lucullus is the *brain* of `Riddle`. It coordinates the event-handling chain and the config for every Event-Handling component.

**Components**

**clacker/wiot:** Subscribes to the IBM Watson IoT gateway topic. It consumes and publishes all incomming events to the first event-handling component defined in the event-handling chain.

**trigger/openwhisk:** Subscribes to the `lucullus` event queue, which contains all by the event chain handled events. Each incomming event on this cue triggers an action in OpenWhisk. 

### CookBook - API

the CookBook is Lucullus' cook book, the API.

### DB - Data Base

DB is the Data Base of Lucullus and saves all configs for Riddle.

## FastFood - Event Gateway (Naming not final)

FastFood is the IoT Gateway (IBM Watson IoT) of Riddle. All incoming events are published at that component and consumed by Lucullus Clacker.

## Riddle-Screen - Event-Handler

Riddle-Screen is a collection of event-handling components. Each component is processing events in his associated message pot (topic).

## Honey Pot - Message Bus

Honey Pot is the message bus of riddle.
