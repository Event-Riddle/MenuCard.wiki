# Lucullus

- Author: Julian Skupnjak
- Git: https://github.com/Event-Riddle/lucullus

---

As the center component of the Riddle microservice architecture, lucullus performs tasks on a number of fronts.

![lucullus](images/lucullus.png)


**1) Package:** `wiot`

On startup, lucullus establishes a connection to the *IBM Watson IoT Platform* and consumes all ingcoming messages according the [publish-subscribe pattern](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern). The protocol used for message exchange is [MQTT](http://mqtt.org/).

If no Event-Handling Chain is active, all messages are passed directly to trigger OpenWhisk actions.

**2) Package:** `api`

Based on the user configuration, which is saved in the Lucullus DB (LDB), lucullus collects all required information via RESTful API to coordinate and run the event-handling chain.

The sequence information of the event-handling components is specified in the `chain` array of the `user` configuration (`riddle-api.myblumix.net/api/v1/config/user`):

```
{
  "chain":[filter, correlator],
  ...
}
```

**3) Packages:** `api`, `honeypotconn`

Lucullus processes the chain to start the components with all required parameters. Each components receives two major parametes:

- **topic:** gives information about who is the next event-handling component in the chain.
- **config:** contains all "event-handlign" configuration information for the component (e.g. which value needs to be filtered, correlated)

Once all components are started, lucullus publishes all messages to the queue in the message bus of the first component in the chain.

**4) Packages:** `api`, `openwhisk`

All handled/not handled (depends on the user configuration) events end up inside the message bus in the `lucullus queue`. Each message in this queue causes an trigger of an specified *Whisk* action. The actions are triggerd via the [Whisk RESTful API](http://petstore.swagger.io/?url=https://raw.githubusercontent.com/openwhisk/openwhisk/master/core/controller/src/main/resources/whiskswagger.json).

**5) Package:** `api`, `wiot`, `honeypotconn`

Lucullus counts all incoming (before event-handnling chain) and all outgoing (after event-handling chain) messages. The User Interface and lucullus keep a constant [WebSocket](https://de.wikipedia.org/wiki/WebSocket) connection open to stream the message count.


---

_Author: Julian Skupnjak (Software Engineer @IBM Bluemix)_
