>Create data selection sets.  One "prunes" to select desired data rows, or to discard unwanted rows.  

>Returns 0 (zero) on success.  Returns -1 if an error occurs.


## Syntax
```javascript
ApplyPrune(inputs, operation, bfi, values, outputs)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| inputs | An array of prune set keys.  Select from rows contained within the input sets. |
| operation | prune operation; "value", "range", "scan", "mask", or "compare" |
| bfi | The column to select from |
| values | An array of values to use in the selection process |
| outputs | The output sets to save; "match", "leftover", "greaterthan", or "lessthan" |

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

// Select all rows with Category = "Animal" or Category = "Vegetable"
// Save (mark) the matching rows in the set named "keep."
// The non-matching (leftover) rows are contained in the "drop" set.
if (db1.PruneBracket(0, "value", 2, ["Animal","Vegetable"], {"match": "keep", "leftover" : "drop"}))
  return;
```