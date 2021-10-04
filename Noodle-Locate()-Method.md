>Find lines (rows) within a specified input set.
>
>The call parameter locateData is an object with the following properties:
>
>* operation - "Next" = find next match, or "Previous" = find previous match
>* set - a set key output by [PruneBracket](https://github.com/znarkd/Noodle/wiki/Noodle-PruneBracket()-Method)
>* page - Starting page
>* line - Starting line
>* starthere - Boolean, include the row at page/line if true (optional, default is false)

> The method returns 0 (zero) when a match is found.  The locateData.page and locateData.line properties are updated to point to the match.
>
> Returns -1 if there is no match.


## Syntax
```javascript
Locate(locateData)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| locateData | locate criteria object |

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

// Select all rows with Item = "Flower"
// Save (mark) the matching rows in the "keep" set bitstring
if (db1.PruneBracket(0, "value", 3, "Flower", {"match": "keep"}))
  return;

// Find the "keep" rows
var loc = {};
loc.set = "keep";
loc.page = 1;
loc.line = 0;
loc.operation = "Next";

while (!db1.Locate(loc)) {
  // loc.page and loc.line have been updated to point to the matching line
}
```