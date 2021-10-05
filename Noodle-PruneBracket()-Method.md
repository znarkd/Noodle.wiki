>Create data selection sets.  One "prunes" to select desired data rows, or to discard unwanted rows.
>
>Implement a [PruneValues](https://github.com/znarkd/Noodle/wiki/Noodle-PruneValues()-Override) method in the data source to customize PruneBracket.
>
>Returns 0 (zero) on success.  Returns -1 if an error occurs.

### Prune operations

###### value
>Select values that equal a given value.  Retain either match or leftover (non-matching) sets.

###### range
>Select values that fall within a range pair.  Retain either match or leftover sets.

###### scan
>Select values that contain a specified string.  Retain either match or leftover sets.

###### regex
>Select values that match a regular expression.  Retain either match or leftover sets.

###### mask
>Synonym for regex operation

###### compare 
>Compare two columns.  Retain match, greater_than, or less_than sets.

## Syntax
```javascript
PruneBracket(inputs, operation, bfi, values, outputs)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| inputs | A set key value, or an array of set keys.  Select from rows contained within the input sets. Use 0 to select from all active rows. |
| operation | prune operation; "value", "range", "scan", "mask", "regex", or "compare" |
| bfi | Index of the column to select from; or for the compare operation, the two columns to compare. |
| values | Values to use in the selection process |
| outputs | Key-value pairs of the output sets to retain; "match", "leftover", "greater_than", or "less_than" |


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