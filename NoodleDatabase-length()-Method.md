>Returns the number of lines (rows) in the database.


## Syntax
```javascript
length()
```

## Parameter Values
None

## Example
```javascript
var ndl = new NoodleDatabase();
let n = ndl.length();    // n = 0

let field = ndl.createField("1","T1","Category","12");
ndl.AddField(field);

ndl.push();
n = ndl.length();        // n = 1
```
