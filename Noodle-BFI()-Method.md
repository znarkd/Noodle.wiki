>Returns field index

## Syntax
```javascript
BFI(fieldName)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| fieldName | Field label string |

## Example
```javascript
var db1 = new Noodle(items, ["Seq","Category","Item","Count"]);

db1.BFI("Item");  // Returns 3
```
