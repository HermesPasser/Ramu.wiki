``static bool`` [Ramu.Utils](Ramu.Utils).isEmpty(obj)   

## Parameters
- ``Object`` **obj**: Object to be checked.  

## Return
``bool``: Return true if the object is empty and false if not.  

## Description
Checks if the object is empty.
```javascript
const ramuLogo = Ramu.Utils.getImage("https://i.imgur.com/E0Z8YMr.png");
let sprite;
if (Ramu.Utils.imageIsLoaded(ramuLogo)){
   sprite = new Sprite(ramuLogo, 20, 20, 20, 20);
} else {
  console.log('the image is takign too long');
}
``` 
