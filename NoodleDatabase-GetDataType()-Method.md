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
ndl = new NoodleDatabase();
let field = ndl.createField("1","T1","Category","12");
ndl.AddField(field);

let type = ndl.GetDataType(1); // type = 'T'
```
