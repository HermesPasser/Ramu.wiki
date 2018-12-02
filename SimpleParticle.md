``class`` SimpleParticle : [GameObj](GameObj)

## Description
Make a horizontal panorama effect using sprites.  

**Note:** This class is depreciated.

## Constructor Parameters
img, rect, lifeSpan, particleNumber
- ``Image Object`` **img**: Panorama image.  
- ``int`` **x**: Position in x.  
- ``int`` **y**: Position in y.  
- ``int`` **w**: Width.   
- ``int`` **h**: Height. 
- ``float`` **velocity**: X velocity. (optional, default is 20)   

You can test this snippet of code [here](https://hermespasser.github.io/p/ramu/tryramu/?let%20img%20=%20Ramu.Utils.getImage(%22https://github.com/HermesPasser/Ramu/blob/master/demos/img/montains.png?raw=true%22);%0Alet%20panorama%20=%20new%20Panorama(img,%200,%200,%20500,%20500);%0ARamu.init();).
```javascript
let img = Ramu.Utils.getImage("https://github.com/HermesPasser/Ramu/blob/master/demos/img/montains.png?raw=true");
let panorama = new Panorama(img, 0, 0, 500, 500);
``` 

## Properties
- [destroyOnEnd ](SimpleParticle.destroyOnEnd)   
- [drawPriority](SimpleParticle.drawPriority)   
- [isOver](SimpleParticle.isOver)   
- [lifeSpan](SimpleParticle.lifeSpan)   
- [particleNumber](SimpleParticle.particleNumber)   

## Public Methods
- [addToPosition](SimpleParticle.addToPosition)   
- [init](SimpleParticle.init)   
- [setDrawPriority](SimpleParticle.setDrawPriority) 
- [start](SimpleParticle.start)   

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