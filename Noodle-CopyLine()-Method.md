>Copy a line within the columnar portion of a data view page.

## Syntax
```javascript
CopyLine(page, line)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| page | Page number in data view |
| line | Line number in page |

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
db1.EnterHeader(2);
db1.EnterColumnar(3);
db1.GenerateView();

// The “Bird” row is copied (because it is first in the sort order)
var page = 1;
var line = 1;
db1.CopyLine(page, line);

```
