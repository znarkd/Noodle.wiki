>Customize how Noodle sorts and groups rows by implementing this method in a data object.

## Syntax
```javascript
Compare = function(data, a, b, sortFields)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| data | The dataset to be sorted |
| a | First row for comparison |
| b | Second row for comparison |
| sortFields | Array of fields to sort by |

## Example
```javascript
var items = [
  ["1","Vegetable","Tree","1"],
  ["20","Animal","Bird","1"],
  ["3","Mineral","Diamond","1"],
  ["40","Vegetable","Flower","1"],
  ["5","Vegetable","Grass","1"],
  ["60","Animal","Cat","1"],
  ["7","Animal","Dog","1"],
  ["80","Mineral","Ruby","1"],
  ["9","Mineral","Quartz","1"]
];
items.Compare = function(data, a, b, sortFields) {
  var i, fx, rc;
  var aRow = data[a], bRow = data[b];
  for (i = 0; i < sortFields.length; i++) {
    fx = sortFields[i] - 1;
    if (fx === 0 || fx === 3) {
      rc = aRow[fx] - bRow[fx];
      if (rc != 0)
        return rc;
    }
    else {
      rc = aRow[fx].toString().localeCompare(bRow[fx].toString());
      if (rc != 0)
        return rc;
    }
  }
  return 0;
}

```
