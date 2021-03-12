>Customize Noodle’s [Nline](https://github.com/znarkd/Noodle/wiki/Noodle-Nline()-Method) method by implementing this method in a data object.

## Syntax
```javascript
this.length = function() { ... }
```

## Parameter Values
None

## Example
```javascript
var phantomData = {};
phantomData.length = function() { return 1000; }
phantomData.LineValue = function(line, bfi) {
  if (bfi === 1) return line;
  
}

var db1 = new Noodle(phantomData, ["Num", "Char"]);
```
