_Author: Charalampos Georgiadis (Software Engineer @ axregio3)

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
We have two api endpoints which are listenen to the post calls to activate and deactivate.
/ativate activates our filter instans and passes the filter settings from the user interface.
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

### honeypot/honeypot.js


### filter/filter.js
![filter](https://github.com/Event-Riddle/MenuCard/blob/master/img/filteEvent.png)