``static image`` [Ramu.Utils](Ramu.Utils).getImage(src)   

## Parameters
- ``string`` **src**: Image source (link/filepath).  

## Return
``image``: The image.  

## Description
Get a image from the ``src``.  
```javascript
const img = Ramu.Utils.getImage("https://i.imgur.com/E0Z8YMr.png");
let ramuLogo = new Sprite(img, 10, 10, 50, 50);
``` 
