``static class`` Ramu  
## Description
Control de game loop, events and canvas.  

While Ramu is running it will call the [GameObjs](GameObj)/[Drawables](Drawable)/[Collisors](Collisor) methods in this order:
- start
- checkCollision
- update
- draw

**Note** that draw is the only one that is called even with [inLoop](inLoop) being false.

## Properties
[callDestroy ](Ramu.callDestroy)  
[callSortCollision](Ramu.callSortCollision)  
[callSortDraw](Ramu.callSortDraw)  
[callSortUpdate ](Ramu.callSortUpdate)  
[canvas](Ramu.canvas)   
[ctx](Ramu.ctx)   
[debugMode](Ramu.debugMode)  
[height](Ramu.height)  
[inLoop](Ramu.inLoop)   
[time.delta](Ramu.time.delta)   
[VERSION](Ramu.VERSION)  
[width](Ramu.width)  

[pressedKeys](Ramu.pressedKeys)  

[lastKeysPressed](Ramu.lastKeysPressed)  

[clickedPosition](Ramu.clickedPosition)  

[mousePosition](Ramu.mousePosition)  

## Static Methods
[init](Ramu.init)
