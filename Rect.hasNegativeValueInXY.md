``static bool`` [Rect](Rect).hasNegativeValue(rect)   

## Parameters
- [``Rect``](Rect) **rect**: Rect that will be checked. 

## Return
A bool that represents if has a negative value or not ``x`` or ``y``.  

## Description
Check if a rect has a negative value ``x`` or ``y``. 
```javascript
Ramu.init(25,25);
let gameObj = new GameObj(30, 50, 3, 2);

if (Rect.hasNegativeValue(gameObj.toRect())
   gameObj.destroy();
``` 
See also [Rect.hasNegativeValue](Rect.hasNegativeValue) and [Rect.hasNegativeValueInWH](Rect.hasNegativeValueInWH).