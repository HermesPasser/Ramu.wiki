[Audio](Audio).play(startAt = 0)   

## Parameters
- ``float`` **startAt**: Where in the audio will begin. (optional, default is 0)  

## Description
Play the audio.  

You can test this snippet of code [here](https://hermespasser.github.io/p/ramu/tryramu/?let%20symphony5%20=%20new%20Ramu.Audio(%22https://upload.wikimedia.org/wikipedia/commons/a/ae/Wolfgang_Amadeus_Mozart_-_Klarinettenkonzert_A-Dur_-_3._Rondo_%2528Allegro%2529.ogg%22);%0A%0Asymphony5.play();%0A%0ARamu.init();).
```javascript
let symphony5 = new Ramu.Audio("https://upload.wikimedia.org/wikipedia/commons/a/ae/Wolfgang_Amadeus_Mozart_-_Klarinettenkonzert_A-Dur_-_3._Rondo_%28Allegro%29.ogg");
symphony5.play();
``` 
See also [Audio.pause](Audio.pause), [Audio.resume](Audio.resume) and [Audio.stop](Audio.stop).  
