_Author: Charalampos Georgiadis (Software Engineer @ axregio3)

# Cuisine

The cuisine is mainly concerned with the construction of the Ui.

# Components

## AngularJs
The UI was build with [AngularJs](https://angularjs.org/) wich is a structural framework for dynamic web apps.
To add AngularJs to your project you just have to download the library from the official website and add it to your javascript folder.

## JQuery
[JQuery](https://jquery.com/) is a fast, small, and feature-rich JavaScript library. 
We use the CDN library from JQuery to build the Voting-diagrams.

## Bootstrap
[Bootstrap](http://getbootstrap.com/) makes front-end web development faster and easier.
We use Bootstrap for the styling of the UI. To add Bootstrap to your project you just have to download the
library and add it to your css folder.

## CanvasJS
To show the incoming events we gonna use [CanvasJS](http://canvasjs.com/). 
With CanvasJs and the connection via websockets to the hhz-proton-server we make responsive charts which run across devices.

# Structure

 ![struct]( https://github.com/hhz-hackathon-2017/IotHackathon/blob/master/structure.png) 
#### Example for loading behaviour
 ![agView](https://github.com/hhz-hackathon-2017/IotHackathon/blob/master/angular.view.png)

## Design
At the same time, we have kept to the colors and shapes of [IBM Bluemix](https://console.ng.bluemix.net/). In addition to our own css, we have also used [Bootstrap](http://getbootstrap.com/) and other libraries to generate a fast development.
Since Bluemix used [material design](https://material.io/guidelines/) we have rebuild styling parts but we also use stylings from other developers to guarantee a unique user experience. 
Gadgets have also been implemented, e.g. Drag and drop or connection pulping elements with svg.
In order To show the user that his activities trigger something and keep in active in the happening.

### first concept

![ui_](https://github.com/Event-Riddle/MenuCard/blob/master/img/ui_pic.PNG)
![ui](https://github.com/Event-Riddle/MenuCard/blob/master/img/ui_components.PNG)

### index.html
All librarys, controller, models and router are bound in the index.html.
By using the AngularJs widget "ui-view" the individual html pages are loaded dynamically to the index.html.

```
  <div ui-view>
        <!--Content here -->
  </div>
```
### app.model
To get structure to our project external libraries are separated from our own doveloped module-libraries.

```

```

### core.model
In the core model third party libraries are added. actually we don't use other angular libs but we provide with the core model scalability,  you can just inject angular libs to the root scope by reference the third party libraries in the core model.

```
(function () {
  angular.module('hackarthon.core',[

    'ui.router',
    'third-party'

  ]);
})();

```

### core.router
The core router is responsible for the routing between the individual html pages and the other routers. In case of non-existent destination addresses, the dashboard is always called.

```

```

## dashboard

### dashboard.ctr.js
#### connection

## User Web Interface

Check the UI:

http://riddle.mybluemix.net/#/struct



## Code-architecture



