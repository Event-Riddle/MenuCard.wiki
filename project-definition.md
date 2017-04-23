# Riddle - A Cognitive Event Handling Service

## Project Idea

IBM OpenWhisk provides a distributed compute service to execute application logic in response to events (Event-Based Platform – EBP). The pricing model is activation based, i.e. the customer is only charged for code really running.
The basic idea is to add customer value by preventing unnecessary activations of code on EBPs by reducing an arbitary amount of incoming events to a lower amount of relevant events

## Research Questions & Scope

- How are present Event-Based Platforms (i.e. Amazon Lambda, Microsoft Azure Funktions) used on the market?

- How incoming events can be handled useful and in an intelligent way so that only important  and relevant events are activating code on a event-based platform?

- How existing correlation technologies can be combined with innovative cognitive solutions?

## Problem Statement

Event providers, e.g. IoT-Devices, are sending events directly to the event-based serverless computing platforms (e.g. IBM OpenWhisk). The reception of an event yields the execution of a (set of) fuction(s) (aka action in IBM OpenWhisk). At this stage, no additional logic is applied, thus each incoming event triggers a function.

![](images/init-sit.png)

The capabilities required are:

- Ability to scale indefinitely and spike-like, e.g. in event-storm scenarios
- Means to filter events (eg drop b/c of fixed rules, de-duplication, etc.)
- Means to correlate events (e.g. only execute something if event A occurs and within 3 mins event B doesn't occur)

## Proposed Solution

![](images/des-sit.png)

The proposal is to enhance event-based serverless computing platforms (such as OpenWhisk) with event-handling capabilites. This event-handling component is either supposed to be pre-pended or integrated with the platform and is supposed to handle large amounts of incoming events (event-storms). In order to address the said deficiencies, the Event-Correlator is supposed to consist of different functionalities. These include:

- Event-Filtering
- Event-Aggregation
- Event-Maskinging
- Event-De-Duplicating
- Event-Correlation

All these functionalities can be combined arbitrarily or used as stand-alone features. In other words, the output of each functionality can be used as input to any other functionality or provided directly to the event-action platform (e.g. OpenWhisk). If the use of one or more functionalities is not needed they can be excluded.

**Event-Filtering** removes unwanted events from his incoming source and forwards valid events. The filtering process is based on one or more concatinaded static rules which are defined by the user.

**Event-Aggregation** bundles similar but not identical events. This can be events with same identifiers but different values or vice versa or events with same identifiers and similar values.

**Event-Masking** forwards events only from wanted event-sources. Events from unwanted event-sources are ignored.

**Event-De-Duplicator** merges all identical incoming events.

**Event-Correlation** defines one or more logical rules for incoming events. The rules are implemented as functions and are able to compare two or more successive events.

### The Cognitive Part

To make the service more efficient, the idea is to enhance the event-handler with a cognitive component, which is able to assign or suggest rules to the event-handler based on the incomming and outgoing event messages.

## Benefits & Technicity

- More efficient (i.e. higher scalability) and more intelligent handling of events
- Reduced network load and code activations on event-aased platforms (e.g. OpenWhisk)
- Improved performance by not overloading the event-action platform with neglectable events
- Higher cost-efficiency as neglectable events do not cause the execution of actions anymore
- Enhancement of the programming model, e.g. higher level of expressive power

---

_Author: Julian Skupnjak (Software Engineer @ IBM Bluemix)_
