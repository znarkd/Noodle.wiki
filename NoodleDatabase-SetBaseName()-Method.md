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
ndl = new NoodleDatabase();
ndl.SetBaseName("sample");
let basename = ndl.GetBaseName();  // basename = "sample"
```
