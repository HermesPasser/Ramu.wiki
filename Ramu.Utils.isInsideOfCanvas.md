``static bool`` [Ramu.Utils](Ramu.Utils).isInsideOfCanvas(gameObject)   

## Parameters
- [``gameObject``](GameObj) **gameObject**: gameObject to be checked.  

## Return
``bool``: Return true if the gameObj is inside of the canvas and false if not.  

## Description
Checks if the part of gameObject size (x,y,w,h) is inside of the canvas.  
```javascript
let gameobj = new GameObj(1, 2, 4, 4);

if (Ramu.Utils.isInsideOfCanvas(gameobj)){
   console.log('is inside');
} else {
  console.log('is not');
}
``` 
See also [Ramu.Utils.isOutOfCanvas](Ramu.Utils.isOutOfCanvas)