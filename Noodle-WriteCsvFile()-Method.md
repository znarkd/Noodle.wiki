>Create a CSV file composed of all active rows.  All data columns are included in the file.
>
>If the save parameter is true, the file is downloaded via the web browser.  Otherwise, the output is returned to the caller.

## Syntax
```javascript
WriteCsvFile(fn, separator, save)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| fn | Output file name |
| separator | The separator character used in the CSV output |
| save | Boolean, download the output? |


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

// Select all "Animal" rows
if (db1.PruneBracket(0, "value", 2, "Animal", {"match": "keep"}))
  return;

// Apply the prune.  Only "Animal" rows are active.
if (db1.ApplyPrune("keep"))
  return;

// Save a CSV file with comma as the column separator
db1.WriteCsvFile("test.csv", ",", 1);
```

#### Output file
```text
Seq,Category,Item,Count
2,Animal,Bird,1
6,Animal,Cat,1
7,Animal,Dog,1
```