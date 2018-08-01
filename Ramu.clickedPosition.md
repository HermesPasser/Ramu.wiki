``Object`` [Ramu](Ramu).clickedPosition

## Attributes
- ``int`` **X**: Mouse/touch position in x.
- ``int`` **Y**: Mouse/touch position in y.  

## Description
Object with clicked/touched position on canvas. The object is emptied on the end of frame.   
```javascript
let obj = new GameObj();
if (!Ramu.Utils.isEmpty(Ramu.clickedPosition)){
   obj.x = Ramu.clickedPosition.X;
   obj.y = Ramu.clickedPosition.Y;
}
```
See also [Ramu.mousePosition](Ramu.mousePosition).