[GameObj](GameObj).setActive(bool)   

## Return
``bool``: Set if it will be active or not.  

## Description
Enable/Disable the GameObj, if is false then the GameObj will not be called by the game loop.  

You can test this snippet of code [here](https://hermespasser.github.io/p/ramu/tryramu/?let%20txt%20=%20new%20Text(%22is%20active%22,%2010,%2010,%20100);%0Alet%20obj%20=%20new%20GameObj();%0Alet%20time%20=%200;%0A%0Aobj.update%20=%20function()%7B%0A%20%20%20if%20(time%20%3E%205)%7B%0A%20%20%20%20%20%20txt.setActive(false);%0A%20%20%20%7D%0A%20%20%20time%20+=%20Ramu.time.delta;%0A%7D;%0A%0ARamu.init();).
```javascript
let txt = new Text("is active", 10, 10, 100);
let obj = new GameObj();
let time = 0;

obj.update = function(){
   if (time > 5){
      txt.setActive(false);
   }
   time += Ramu.time.delta;
};

Ramu.init();
``` 
