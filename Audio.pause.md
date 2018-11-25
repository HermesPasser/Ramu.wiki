[Audio](Audio).pause()   

## Description
Pause the audio.  

You can test this snippet of code [here](https://hermespasser.github.io/p/ramu/tryramu/?let%20symphony5%20=%20new%20Ramu.Audio(%22https://upload.wikimedia.org/wikipedia/commons/0/02/BeethovenSymphony5Mvt4Bar244.ogg%22);%0A%0Asymphony5.play();%0A%0AsetTimeout(function()%7B%20%0A%20%20%20symphony5.pause();%0A%7D,%2010000);%0A%0ARamu.init();).
```javascript
let symphony5 = new Ramu.Audio("https://upload.wikimedia.org/wikipedia/commons/0/02/BeethovenSymphony5Mvt4Bar244.ogg");
symphony5.play();
setTimeout(function(){ 
   symphony5.pause();
}, 10000);
``` 
See also [Audio.play](Audio.play), [Audio.resume](Audio.resume) and [Audio.stop](Audio.stop).  
