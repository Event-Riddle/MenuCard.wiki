# Riddle-Correlator

- Author: Julian Skupnjak
- Git: https://github.com/Event-Riddle/riddle-correlator

---
The Riddle-Correlator is an event-handling correlation service. In general, a corrlation is defined as dependency between two or more parameters. The correlation in our szenario is a time based dependency for a specific message type. The two parameters, that are dependent to each other are the following:

- **Time Treshold**
- **Time Pitch**

The correlator only passes messages, that exceed the **time treshold** (e.g. 1 minute). However, the treshold can only be reached if a message holds a constant value or value range for the time defined by the **pitch** (e.g. 1 second). To implement this behaviour, the `riddle-corrlator` temporarly saves the first incomming message at time *t*. When the second message arrives at time *t+1*, the corrlator computes the time difference between the first and the second message and compares the result with the *pitch* value. If the the time difference is smaller than the *pitch*, the second message is also temporarly saved, otherwise both, the first and the second message are dropped. Now, the third message arrives at time *t+2*. The correlator this time, computes the time difference between message 2 and 3 and compares it again with the *pitch* value. If the difference matches the *pitch* range, message 2 is dropped and 3 is saved for comparisson with the next incoming message. At this point, the time difference between message 3 and 1 is also computed, but this time it is compared to the *time treshold*. If the time difference exceeds the *threshold* the message passes the correlator. This is the case until one incoming message is not matching the *pitch* anymore. If this is the case, all messages are dropped and the algorithm starts over. The following figure describes the basic logic of the algorithm:

![correlator](images/correlator.png)

---
_Author: Julian Skupnjak (Software Engineer @IBM Bluemix)_
