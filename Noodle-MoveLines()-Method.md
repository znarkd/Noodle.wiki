>Move lines within a data view.
>
>The lines are moved to the specified position.  This position is temporary.  If the user changes data view screens, or if the dataset is saved, the lines are repositioned to their natural sort order location.  It's up to the user to make data changes to preserve the desired line positioning.


## Syntax
```javascript
MoveLines(targetPage, atTargetLine, sourcePage, sourceLine1, sourceLineLast)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| targetPage | Destination page number in data view |
| atTargetLine | Destination line number in page |
| sourcePage | Source page number in data view |
| sourceLine1 | First line to move |
| sourceLineLast | Last line to move |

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
db1.EnterColumnar(1);
db1.EnterColumnar(3);
db1.GenerateView();

// Move 2 lines from Page 2 to Page 1
db1.MoveLines(1, 1, 2, 2, 3);

// Page 1 now has 5 lines
var numLine = db1.LineCount(1);

var text;
text = db1.GetValue(1, 1, 3); // text = "Ruby"
text = db1.GetValue(1, 2, 3); // text = "Quartz"
text = db1.GetValue(1, 3, 3); // text = "Bird"
```
