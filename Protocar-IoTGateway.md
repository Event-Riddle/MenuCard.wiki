[< back](https://github.com/Event-Riddle/MenuCard/wiki)

To visualize incoming data you can use customizable "Board" and "Card" in Watson IoT.

The following steps are only a recommendation. There are many options to customize der visualization of data in Watson IoT!

- login on [IBM Bluemix](https://console.ng.bluemix.net)
- in the left-sided navibar navigate to `Services->Internet of Things`
- click on `Launch` -> you are now in the watson-iot-dashboard
- in the left-sided navibar click `BOARDS`
- click on `add new board` and add all necessary informations (name, description etc.)
- click on your new board and what you see is: nothing! :)
- click on `add new card`
- choose the visualization-type
- select your device which was added before in the prerequisites

**the incoming data must have a unique key to identify and use it in a card! `{key:value}` with e.g. `{speed:100}`**

- click on `+ new dataset` and set up (example with {speed:100}):
    ```  
    event-type: input
    property: speed
    name: Speedometer
    typ: integer
    min: 0
    max: 320
    ```
- select the final visualization and size
- set the color and save

Hint: A card can aligned via drag'n'drop an a board.


***
_Author: Öznur Öner (Technical Lead @ Center for Personalized Medicine / UKT-University Hospital Tübingen)_