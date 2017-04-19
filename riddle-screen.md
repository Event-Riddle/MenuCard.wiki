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

```
// start filter
app.post('/activate', function(req, res) {
  console.log("i was activated");

  if(req.body !== undefined && Object.keys(req.body.filterinfo).length !=0){
    console.log("request body: ");
    console.log(req.body.filterinfo);

    var common_options = req.body.filterinfo;

    startFilter(common_options, req.body.topic);
  }else {
    console.log("request body is empty");
    console.log(req.body.filterinfo);
    res.end('filter was stoped - response 409 empty request body!');
    return false;
  }

  res.end('filter was activated - response 200 OK ');
});
``

### honeypot/honeypot.js


### filter/filter.js
![filter](https://github.com/Event-Riddle/MenuCard/blob/master/img/filteEvent.png)