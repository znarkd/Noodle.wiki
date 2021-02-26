>Add a field to the header portion of a new data view.
>
>One must call InitializeView prior to adding fields to a data view.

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
var db1 = new Noodle(yourData);
db1.InitializeView();
db1.EnterHeader(2);
db1.EnterHeader(4);
```
