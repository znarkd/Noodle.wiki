> Returns an array containing the names of all database columns, ordered as they appear in the database.

## Syntax
```javascript
GetFieldLabels()
```

## Parameter Values
None

## Example
```javascript
ndl = new NoodleDatabase();
let field = ndl.createField("2","B","Amount","5");
ndl.AddField(field);
field = ndl.createField(1,"T1","Answer",8);
ndl.AddField(field);
field = ndl.createField(4,"D","Date",10);
ndl.AddField(field);

let labels = ndl.GetFieldLabels();  // labels = ["Amount","Answer","Date"]
```
