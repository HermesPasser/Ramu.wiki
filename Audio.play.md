[Audio](Audio).play(startAt = 0))   

## Parameters
- ``float`` **startAt **: Where in the audio will begin. (optional, default is 0)  

## Description
Play the audio.  

You can test this snippet of code [here](https://hermespasser.github.io/p/ramu/tryramu/?/*%20will%20not%20execute%20because%20the%20browser%20just%20allow%20music%20to%20be%20played%20after%20user%20interaction*/%0A%0Alet%20symphony5%20=%20new%20Ramu.Audio(%22https://upload.wikimedia.org/wikipedia/commons/0/02/BeethovenSymphony5Mvt4Bar244.ogg%22);%0A%0Asymphony5.play();%0A%0ARamu.init();).
```javascript
let symphony5 = new Ramu.Audio("https://upload.wikimedia.org/wikipedia/commons/0/02/BeethovenSymphony5Mvt4Bar244.ogg");
symphony5.play();
``` 
See also [Audio.pause](Audio.pause), [Audio.resume](Audio.resume) and [Audio.stop](Audio.stop).  
