``static`` [Ramu](Ramu).init(width, height)   

## Parameters
- ``int`` **width**: Width of the canvas. (optional, default is 500)  
- ``int`` **height**: Height of the canvas. (optional, default is 500)  

## Description
Setup Ramu and call the game loop. 

**Note** that it will throw an error if the code is called outside of a *body* tag.  
Called without parameters:  
```javascript
Ramu.init();
``` 
Called with parameters
```javascript
Ramu.init(200, 300);
``` 
