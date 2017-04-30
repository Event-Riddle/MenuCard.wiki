# Design Patterns used in this Project

## 1. Even-Driven Architecture

The overall achitecture is based on the ["Event-Driven Architecture"](https://en.wikipedia.org/wiki/Event-driven_architecture#Event_stream_processing), which is a Software Architecture for the production, detection, consumption of, and reaction to events.

![design](images/szenario.png)

In the szenario overview we can see the different components of the Event-Driven Architecture:

* Event-Generator: Protocar
* Event-Channel: Watson IoT-Gateway
* Event-Processing: Riddle
* Event-Activity: OpenWhisk

## 2. Publish-Subscribe Pattern

The [Publish-Subscribe Pattern](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) is highly used in this project. Looking at the design overview of riddle...

![des](images/riddle-design.png)

...the pattern appear between the following componets:

* `Controller` - `IoT Gateway`
* `Controller` - Event-Handling components (`Filter`, `Correlator`)
* Between all Event-Handling components

## 3. Model View Whatever

Described in the [Cuisine](cuisine) documentation.

---

Author: Julian Skupnjak
