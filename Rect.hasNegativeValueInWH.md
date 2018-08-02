``static bool`` [Rect](Rect).hasNegativeValueInWH(rect)   

## Parameters
- [``Rect``](Rect) **rect**: Rect that will be checked. 

## Return
A bool that represents if has a negative value or not in ``width`` or ``height``.  

## Description
Check if a rect has a negative value in ``width`` or ``height``. 
```javascript
Ramu.init(25,25);
let gameObj = new GameObj(30, 50, 3, 2);

if (Rect.hasNegativeValueInWH(gameObj.toRect())
   gameObj.destroy();
``` 
See also [Rect.hasNegativeValue](Rect.hasNegativeValue) and [Rect.hasNegativeValueInXY](Rect.hasNegativeValueInXY).