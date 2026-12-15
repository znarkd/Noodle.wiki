>Returns the number of lines (rows) in the database.


## Syntax
```javascript
length()
```

## Parameter Values
None

## Example
```javascript
var db = new NoodleDatabase();
let n = db.length();    // n = 0

let field = db.createField("1","T1","Category","12");
db.AddField(field);

db.push();
n = db.length();        // n = 1
```
