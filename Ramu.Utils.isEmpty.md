``static bool`` [Ramu.Utils](Ramu.Utils).isEmpty(obj)   

## Parameters
- ``Object`` **obj**: Object to be checked.  

## Return
``bool``: Return true if the object is empty and false if not.  

## Description
Checks if the object is empty.

In this example isEmpty will return true. You can test this snippet of code [here](https://hermespasser.github.io/p/ramu/tryramu/?Ramu.init();const%20o%20=%20{};if%20(Ramu.Utils.isEmpty(o)){%20%20new%20Text(%27is%20empty%27,%201,%2010,%20100);}%20else%20{%20%20new%20Text(%27is%20not%27,%201,%2010,%20100);}).
```javascript
const o = {};
if (Ramu.Utils.isEmpty(o)){
  new Text('is empty', 1, 10, 100);
} else {
  new Text('is not', 1, 10, 100);
}
``` 

And in this example isEmpty will return false. You can test this snippet of code [here](https://hermespasser.github.io/p/ramu/tryramu/?Ramu.init();const%20o%20=%20{%20item:%20%22value%22%20};if%20(Ramu.Utils.isEmpty(o)){%20%20new%20Text(%27is%20empty%27,%201,%2010,%20100);}%20else%20{%20%20new%20Text(%27is%20not%27,%201,%2010,%20100);}).
```javascript
const o = { item: "value" };
if (Ramu.Utils.isEmpty(o)){
  new Text('is empty', 1, 10, 100);
} else {
  new Text('is not', 1, 10, 100);
}
``` 