> Adds a new field (column) to the database


## Syntax
```javascript
AddField(newField)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| newField | field object |

## Example
```javascript
db = new NoodleDatabase();
let field = db.createField("1","T1","Category","12");
db.AddField(field);
```
