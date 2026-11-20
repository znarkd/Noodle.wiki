> Create a field object

## Syntax
```javascript
createField(cpl, dataType, fieldName, displayWidth)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| cpl | Specifies the number of bytes allocated to the field in the NoodleDatabase |
| dataType | The [type of data](https://github.com/znarkd/Noodle/wiki/NoodleDatabase-dataType) to be stored |
| fieldName | An alphanumeric identifier. Names may contain letters and numbers and should begin with a letter. |
| displayWidth | Specifies the column width used when displaying the field |

## Example
```javascript
ndl = new NoodleDatabase();
let field = ndl.createField("2","B","Amount","5");
ndl.AddField(field);
```
