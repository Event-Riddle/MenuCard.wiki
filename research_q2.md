- **Author:** Charalampos Georgiadis (Software Engineer @ axregio3)

research question:

> How incoming events can be handled useful and in an intelligent way so that only important and relevant events are activating code on a event-based platform?

For services such as openwhisk, amazone lambda or azure functions there is so far no handling of events.
That's why we use classic handling that could help minimize the costs of iot services.
Filtering components, de-duplication of events that arrive within a certain time to minimize the flow of events. Analytical data collection and correlation in order to allow even relevant information to be passed through are also conceivable in our scenario. Rules can be set by data collection to allow events to occur only at certain times or days.

![message_bus](https://github.com/Event-Riddle/MenuCard/blob/master/img/mb2.png)