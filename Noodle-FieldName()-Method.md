>Returns the name of a dataset field (column)

## Syntax
```javascript
FieldName(bfi)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| bfi | Index of the desired field name |

## Example
```javascript
var db1 = new Noodle(items, ["Seq","Category","Item","Count"]);

db1.FieldName(3);  // Returns "Item"
```
