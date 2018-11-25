[Audio](Audio).play(startAt = 0)   

## Parameters
- ``float`` **startAt**: Where in the audio will begin. (optional, default is 0)  

## Description
Play the audio.  

You can test this snippet of code [here](https://hermespasser.github.io/p/ramu/tryramu/?let%20symphony5%20=%20new%20Ramu.Audio(%22https://upload.wikimedia.org/wikipedia/commons/0/02/BeethovenSymphony5Mvt4Bar244.ogg%22);%0A%0Asymphony5.play();%0A%0Anew%20GameObj().update%20=%20function()%7B%0A%20%20%20if(keyCode.s%20in%20Ramu.pressedKeys)%7B%0A%20%20%20%20%20%20%20symphony5.pause();%0Aconsole.log(%27.%27);%0A%20%20%20%7D%0A%20%20%20if(keyCode.d%20in%20Ramu.pressedKeys)%7B%0A%20%20%20%20%20%20%20symphony5.resume();%0A%20%20%20%7D%0A%7D;%0A%0ARamu.init();).
```javascript
let symphony5 = new Ramu.Audio("https://upload.wikimedia.org/wikipedia/commons/0/02/BeethovenSymphony5Mvt4Bar244.ogg");
symphony5.play();

new GameObj().update = function(){
   if(keyCode.s in Ramu.pressedKeys){
       symphony5.pause();
   }
   if(keyCode.d in Ramu.pressedKeys){
       symphony5.resume();
   }
};
``` 
See also [Audio.pause](Audio.pause), [Audio.play](Audio.play) and [Audio.stop](Audio.stop).  
