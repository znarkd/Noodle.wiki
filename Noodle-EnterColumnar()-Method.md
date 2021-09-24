>Add a field to the columnar portion of a new data view.
>
>One must call [InitializeView](https://github.com/znarkd/Noodle/wiki/Noodle-InitializeView()-Method) prior to adding fields to a data view.

## Syntax
```javascript
EnterColumnar(bfi)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| bfi | Index of the field to add to the columnar detail |

## Example
```javascript
var db1 = new Noodle(yourData);
db1.InitializeView();
db1.EnterHeader(2);
db1.EnterColumnar(4);
```
