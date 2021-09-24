>Add a field sum to the header portion of a new data view.
>
>The data contained in the column specified by bfi is assumed to be numeric.
Rather than listing each column value, the column values are summarized into a single value.
>
>One must call [InitializeView](https://github.com/znarkd/Noodle/wiki/Noodle-InitializeView()-Method) prior to adding fields to a data view.

## Syntax
```javascript
EnterHeaderSum(bfi)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| bfi | Index of the field to add to the header |

## Example
```javascript
var items = [
  ["1","Vegetable","Tree","1"],
  ["2","Animal","Bird","1"],
  ["3","Mineral","Diamond","1"],
  ["4","Vegetable","Flower","1"],
  ["5","Vegetable","Grass","1"],
  ["6","Animal","Cat","1"],
  ["7","Animal","Dog","1"],
  ["8","Mineral","Ruby","1"],
  ["9","Mineral","Quartz","1"]
];
var db1 = new Noodle(items, ["Seq","Category","Item","Count"]);

// Create a new data view; Items by Category
db1.InitializeView();
db1.EnterHeader(2);
db1.EnterHeaderSum(4);
db1.EnterColumnar(3);
db1.GenerateView();
```
