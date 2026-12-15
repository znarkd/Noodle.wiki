> Renames the database to the given name

## Syntax
```javascript
SetBaseName(name)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| name | The new name to assign |

## Example
```javascript
db = new NoodleDatabase();
db.SetBaseName("sample");
let basename = db.GetBaseName();  // basename = "sample"
```
