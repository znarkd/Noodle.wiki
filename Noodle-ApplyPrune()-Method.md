>Select data from the requested input sets.  Non-matching data is discarded from the data view.  
>The data isn't physically deleted, just marked as "pruned" out.
>
>Returns 0 (zero) on success.  Returns -1 if there is no match.


## Syntax
```javascript
ApplyPrune(inputs)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| inputs| A set key value, or an array of set keys |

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

// Select all rows with Category = "Vegetable"
// Save (mark) the matching rows in the "keep" set bitstring
if (db1.PruneBracket(0, "value", 2, ["Vegetable"], {"match": "keep"}))
  return;

// Apply the prune.  Only rows within the "keep" set are shown in the view.
if (db1.ApplyPrune("keep"))
  return;
```