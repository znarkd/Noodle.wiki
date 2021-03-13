>Customize Noodle’s [Nline](https://github.com/znarkd/Noodle/wiki/Noodle-Nline()-Method) method by implementing this method in a data object.

## Syntax
```javascript
this.length = function() { ... }
```

## Parameter Values
None

## Example
```javascript
// A simulated dataset
var simData = [];
simData.length = function() { return 1000; }
simData.LineValue = function(line, bfi) {
  if (bfi === 1) return line;
  return String.fromCharCode((line%26)+65);
}
simData.PutLineValue = function() {};

var db1 = new Noodle(phantomData, ["Num", "Char"]);
```
