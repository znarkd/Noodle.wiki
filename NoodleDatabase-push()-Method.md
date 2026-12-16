> Adds a new row to the database and returns the updated row count.

## Syntax
```javascript
push()
```

## Parameter Values
None

## Example
```javascript
var db = new NoodleDatabase();

let field = db.createField("4","D","Date","10");
db.AddField(field);

let n = db.push();        // n = 1
```