- **Author:** Charalampos Georgiadis (Software Engineer @ axregio3)

# OpenWhisk

The events that are leaked through the event handlers activate our openWhisk action. This was written with nodeJs and sends a message back to the customer by a post call. 

```
var request = require('request');
function main(params) {

if(params.value >= 17){
request.post(
    'http://protocar.ddns.net/rangehood.php?mode=on&value='+params.value,
    //{ json: { key: 'value' } },
    function (error, response, body) {  
        if (!error && response.statusCode == 200) {
            console.log(params.value);
            
        }
    }
);
}else{
    request.post(
    'http://protocar.ddns.net/rangehood.php?mode=off&value='+params.value,
    //{ json: { key: 'value' } },
    function (error, response, body) {  
        if (!error && response.statusCode == 200) {
            console.log(params.value);
            
        }
    }
);
}
return { message: params };
}
```