>Create a new line within the columnar portion of a data view page.
>
> Adds a new row to the dataset.  The header values of the new row match the values of the specified page.
> The columnar values of the new row are blank.
>
> The data source should implement a [push](https://github.com/znarkd/Noodle/wiki/Noodle-push()-Override) method if it is not an array.


## Syntax
```javascript
CreateNewLineOnPage(page)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| page | Page number in data view |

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

// The "Animal" rows are in the first page because that Category sorts first.
var page = 1;

// Create a new “Animal” row
db1.CreateNewLineOnPage(page);
```
