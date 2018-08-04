``static bool`` [Ramu.Utils](Ramu.Utils).imageIsLoaded(img)   

## Parameters
- ``image`` **img**: Image to be checked.  

## Return
``bool``: Return true if the image is loaded and false if not.  

## Description
Checks if an image is loaded.
```javascript
const ramuLogo = Ramu.Utils.getImage("https://i.imgur.com/E0Z8YMr.png");
let sprite;
if (Ramu.Utils.imageIsLoaded(ramuLogo)){
   sprite = new Sprite(ramuLogo, 20, 20, 20, 20);
} else {
  console.log('the image is takign too long');
}
``` 
