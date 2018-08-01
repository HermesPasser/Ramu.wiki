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
TODO: put ir alphabetial order  
[width](Ramu.width)  
[height](Ramu.height)  
[VERSION](Ramu.VERSION)  
[callDestroy ](Ramu.callDestroy)  
[callSortUpdate ](Ramu.callSortUpdate)  
[callSortDraw](Ramu.callSortDraw)  
[callSortCollision](Ramu.callSortCollision)  
[debugMode](Ramu.debugMode)  
[inLoop](Ramu.inLoop)   
[canvas](Ramu.canvas)   
[ctx](Ramu.ctx)   
[time.delta](Ramu.time.delta)   

## Static Methods
[init](Ramu.init)
