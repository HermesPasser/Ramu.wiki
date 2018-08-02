``static bool`` [Rect](Rect).hasNegativeValue(rect)   

## Parameters
- [``Rect``](Rect) **rect**: Rect that will be checked. 

## Return
A bool that represents if has a negative value or not.  

## Description
Check if a rect has a negative value. 
```javascript
Ramu.init(25,25);
let gameObj = new GameObj(30, 50, 3, 2);

if (Rect.hasNegativeValue(gameObj.toRect())
   gameObj.destroy();
``` 
See also [Rect.hasNegativeValueInWH](Rect.hasNegativeValueInWH) and [Rect.hasNegativeValueInXY](Rect.hasNegativeValueInXY).