# Riddle Design Notes

Riddle is a microservice architecture which consists out of 6 major components. All components are hosted on IBM Bluemix.

![alt text](images/riddle-design.png "Riddle Design")

## Cuisine - UI

Cuisine is the user interface for Riddle and is written with AngularJS and NodeJS.

## Lucullus - Control Unit

Lucullus is the kitchen's cooker, the control unit, the brain. It coordinates the pipeline and sets the config for every Event-Handling component.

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
