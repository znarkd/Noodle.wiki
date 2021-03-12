>Revise dataset rows.
Pages, lines and columns (fields) are numbered, starting with 1.  Use a line number of 0 to revise header field values.  Specify both page and line to revise columnar 
values.  One or more rows may be revised.

>Implement a [PutLineValue](https://github.com/znarkd/Noodle/wiki/Noodle-PutLineValue()-Override) method in the data source to customize PutValue.

## Syntax
```javascript
PutLineValue(val, page, line, bfi)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| val | The value to store |
| page | Page number in data view |
| line | Line number in page |
| bfi | Field index |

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

// Create a new data view, Items by Category
db1.InitializeView();
db1.EnterColumnar(2);
db1.GenerateView();

// Store a value
var page = 1;
var line = 1;
var bfi = 2;
db1.PutValue(“Thing”, page, line, bfi);  // Revises the 3 rows “Animal” rows
```
