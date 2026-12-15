> Returns a column's [data type](https://github.com/znarkd/Noodle/wiki/NoodleDatabase-dataType)


## Syntax
```javascript
GetDataType(bfi)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| bfi | column number |

## Example
```javascript
db = new NoodleDatabase();
let field = db.createField("1","T1","Category","12");
db.AddField(field);

let type = db.GetDataType(1); // type = 'T'
```
