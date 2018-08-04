``static bool`` [Ramu.Utils](Ramu.Utils).isOutOfCanvas(gameObject)   

## Parameters
- [``gameObject``](GameObj) **gameObject**: gameObject to be checked.  

## Return
``bool``: Return true if the gameObj is outside of the canvas and false if not.  

## Description
Checks if the gameObject position (x,y) is out of the canvas.  
```javascript
let gameobj = new GameObj(1, 2, 4, 4);

if (Ramu.Utils.isOutOfCanvas(gameobj)){
   console.log('is inside');
} else {
  console.log('is not');
}
``` 
See also [Ramu.Utils.isInsideOfCanvas](Ramu.Utils.isInsideOfCanvas)