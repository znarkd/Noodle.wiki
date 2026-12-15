> Returns an array containing the names of all database columns, ordered as they appear in the database.

## Syntax
```javascript
GetFieldLabels()
```

## Parameter Values
None

## Example
```javascript
db = new NoodleDatabase();
let field = db.createField("2","B","Amount","5");
db.AddField(field);
field = db.createField(1,"T1","Answer",8);
db.AddField(field);
field = db.createField(4,"D","Date",10);
db.AddField(field);

let labels = db.GetFieldLabels();  // labels = ["Amount","Answer","Date"]
```
