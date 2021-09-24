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

// Create a new data view, a Category list
db1.InitializeView();
db1.EnterColumnar(2);
db1.GenerateView();
```

#### Category list screen
![Sample data view](https://znarkd.github.io/Noodle/images/EnterColumnar_Sample.jpg)