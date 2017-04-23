- **Author:** Charalampos Georgiadis (Software Engineer @ axregio3)
- **Git:** https://github.com/Event-Riddle/Riddle-Screen
# Riddle-Screen

Riddle-screen includes all event handling components and is used to reduce unnecessary costly messages that are triggered at openwhysk.

# Event-handling components

## Filter

### app.js

Required components that enable us to run our application on bluemix are integrated here
```
// This application uses express as its web server
// for more info, see: http://expressjs.com
var express = require('express');

// cfenv provides access to your Cloud Foundry environment
// for more info, see: https://www.npmjs.com/package/cfenv
var cfenv = require('cfenv');

// create a new express server
var app = express();

// get the app environment from Cloud Foundry
var appEnv = cfenv.getAppEnv();
```

Here we create a webserver for our app so bluemix can run our app.js.
```
var http = require('http');

// start server on the specified port and binding host
httpserv = http.createServer(app).listen(appEnv.port, function() {
    console.log("server starting on " + appEnv.url);
});
```
We have two api endpoints which are listenen to the post calls to activate and deactivate our event handler chain.
**/ativate** activates our filter instans and passes the filter settings from the user interface.
In addition, we pass to the filter our destination topic that we get from lucullus which is later needed from honeypot.
```
// start filter
app.post('/activate', function(req, res) {
  if(req.body !== undefined && Object.keys(req.body.filterinfo).length !=0){
    var common_options = req.body.filterinfo;
    startFilter(common_options, req.body.topic);
  }else {
    res.end('filter was stoped - response 409 empty request body!');
    return false;
  }
  res.end('filter was activated - response 200 OK ');
});
```
**/stopfilter**  disconnects our filter from honeypot and cut the connection to the topic 

```
// deactivate filter
app.post('/deactivate', function(req, res) {
  var response = stopFilter();
  if(response == false) res.end('filter is not activate - response 400 ');
  res.end('filter was deactivated - response 200 OK ');
});

//stopFilter
function stopFilter(){
  return honeypot.disconnect();
}
```

### honeypot/honeypot.js
honeypot is our control unit to initialize a filter instance, set up the connection to the source and target topic and to also disconnect the connection
```
// connect honeypot
var honeypot = require(__dirname + '/honeypot/honeypot');

// init filter and honeypot
function startFilter(options, topic){
  console.log("filter started");
  // create a new event filter
  var filter = require(__dirname + '/filter/filter');
  //stop anny active filters
  stopFilter();
  filter.init(options);
  honeypot.init("filter", topic);
  honeypot.connect('amqp://vvesrlkq:7cTOIc7-W2awpfANfNqHsFx7tMfocTds@white-swan.rmq.cloudamqp.com/vvesrlkq', filter);
}
```

As soon as an event message arrives to the source topic that we are listening, we send it through our previously created filterinstance. The filter decides if the event should be published to the target topic or should be droped

```
    // Consumer
    function consumer(conn, filter) {
      console.log("subscribe to " + sourceQ);
      var ok = conn.createChannel(on_open);
      function on_open(err, ch) {
        if (err != null) bail(err);
        ch.assertQueue(sourceQ, common_options);
        ch.consume(sourceQ, function(msg) {
          if (msg !== null) {
            ch.ack(msg);
            filtered = filter.filterEvent(JSON.parse(msg.content.toString()));
            if(filtered !== undefined && filtered){
              console.log('publish succeeded');
              console.log("publish event: " + JSON.stringify(filtered));
              puber.sendToQueue(targetQ, new Buffer(JSON.stringify(filtered)));
            }else {
              console.log("event was excluded");
            }
          }
        });
      }
    }
```


### filter/filter.js

Two types of filters were implemented. The first one is a range filter, the second one is a match case filter. 

It is also possibility to include or exclude the incomming event messages. Depending on what was set in the filter configuration includes the logic when an event is passed or not. For example if in the fitler config is set **exclude** the messages that do not match will be passed and the message that match will be droped. 

If the filter confit is set **include**, the messages thet are not matched where droped and the message that match will be passed.

## initialisation
![filter](https://github.com/Event-Riddle/MenuCard/blob/master/img/initScreen2.png)
## message handling
![filter](https://github.com/Event-Riddle/MenuCard/blob/master/img/filteringScreen.png)
## filtering logic
![filter](https://github.com/Event-Riddle/MenuCard/blob/master/img/filter.png)