>Add a field to the header portion of a new data view.
>
>One must call InitializeView prior to adding fields to a data view.

## Syntax
```javascript
EnterHeader(bfi)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| bfi | Index of the field to add to the header |

## Example
```javascript
var db1 = new Noodle(yourData);
db1.InitializeView();
db1.EnterHeader(2);
db1.EnterHeader(4);
```
