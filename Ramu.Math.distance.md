``static float`` [Ramu.Math](Ramu.Math).distance(gameObjectA, gameObjectB)   

## Parameters
- [``GameObj``](GameObj) **gameObjectA**: Rect that will be checked. 
- [``GameObj``](GameObj) **gameObjectB**: Rect that will be checked. 

## Return
``float``: The distance between the parameters.  

## Description
Get the distance between two [GameObjs](GameObj)  
```javascript
let player = GameObj(3, 6);
let enemy = GameObj(6, 6);
let distance = Editing Ramu.Math.distance(player, enemy);

if (distance < 2){
   console.log('died');
   // kill the player
}
``` 
