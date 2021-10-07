>Customize Noodle’s [stringify](https://github.com/znarkd/Noodle/wiki/Noodle-stringify()-Method) method by implementing this method in a data object.

## Syntax
```javascript
stringify = function()
```

## Parameter Values
None

## Example
###### The stringify function defined in NoodleDataBase
```javascript
// Convert the database into a text format for data exchange or saving

this.stringify = function() {
  cleanDataBase();
  removeDuplicateRows();

  var ndl = {};
  ndl.NoodleDatabase = {};
  ndl.NoodleDatabase.name = name;
  ndl.NoodleDatabase.field = field;
  ndl.NoodleDatabase.base = {};
  ndl.NoodleDatabase.base.cpl = base.cpl;
  ndl.NoodleDatabase.base.nline = base.nline;
  ndl.NoodleDatabase.base.block = window.btoa(convertUint8ArrayToBinaryString(base.block));
  ndl.NoodleDatabase.table = table;
  ndl.NoodleDatabase.screen = ndlEditScreen;
  return JSON.stringify(ndl);
}
```
