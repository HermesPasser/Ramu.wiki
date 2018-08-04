``static bool`` [Ramu.Math](Ramu.Math).overlap(rect1, rect2)   

## Parameters
- [``Rect``](Rect) **rect1**: First rect to be checked the second. 
- [``Rect``](Rect) **rect2**: Second rect to be checked the first. 

## Return
``bool``: Returns true if the rect's are overlapping and false if not. 

## Description
Checks if the rect's are overlapping.
```javascript
let r1 = new Rect(3, 5, 6, 7);
let r2 = new Rect(3, 5, 6, 7);

if (Ramu.Math.overlap(r1, r2)){
   console.log('r1 is overlapping the r2');
}
``` 
