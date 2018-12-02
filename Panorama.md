``class`` Panorama : [GameObj](GameObj)

## Description
Make a horizontal panorama effect using sprites. 

## Constructor Parameters
- ``Image Object`` **img**: Panorama image.  
- ``int`` **x**: Position in x.  
- ``int`` **y**: Position in y.  
- ``int`` **w**: Width.   
- ``int`` **h**: Height. 
- ``float`` **velocity**: X velocity. (optional, default is 20)   
```javascript
let img = Ramu.Utils.getImage("https://github.com/HermesPasser/Ramu/blob/master/demos/img/montains.png?raw=true");
let panorama = new Panorama(img, 0, 0, 500, 500);
``` 

## Properties
- [velocity](Panorama.velocity)   

## Public Methods
- [canDraw](Panorama.canDraw)  
- [setDrawPriority](Panorama.setDrawPriority)  

## Inherited Members
- [canDestroy](GameObj.canDestroy)  
- [canUpdate](GameObj.canUpdate)  
- [destroy](GameObj.destroy)  
- [height](GameObj.height)  
- [setActive](GameObj.setActive)  
- [start](GameObj.start)  
- [tag](GameObj.tag)  
- [toRect](GameObj.toRect)  
- [update](GameObj.update)   
- [updatePriority](GameObj.updatePriority)  
- [width](GameObj.width)  
- [x](GameObj.x)  
- [y](GameObj.y)  