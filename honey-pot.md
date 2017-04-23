**Author:** Charalampos Georgiadis (Software Engineer @ axregio3)

# honey-pot / message-bus

We wanted to decoupled our components such that applications can be easily added or removed without affecting the others. To achieve this we use the bluemix service CloudAMQP wich is actually use RabbitMQ. 

By introducing topics for each of our event handlers and interacting with riddle-screen, the messages sent to a topic can be retrieved, processed and forwarded to the next topic in the chain. The information who is next in the chain and is to receive the message will be provided for every event handler from lucullus.

![message_bus](https://github.com/Event-Riddle/MenuCard/blob/master/img/mb.png)
