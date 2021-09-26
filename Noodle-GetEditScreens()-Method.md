>Returns an array of the currently existing edit screen objects.
>If a data source has defined an [GetEditScreens](https://github.com/znarkd/Noodle/wiki/Noodle-GetEditScreens()-Override) function,
>data view layouts are obtained from that function.
>
>Edit screen objects contain the following properties:
>
>* name - a string that contains the screen name
>* header - an array of field objects.  These fields will be displayed in the screen header.
>* columns - an array of field objects.  These fields will be displayed in the screen detail.
>
>Field objects contain the following properties:
>
>* field - a string that contains the field name
>* width - the display width to use for the field (optional)

## Syntax
```javascript
GetEditScreens()
```

## Parameter Values
None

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

var baseType = db1.GetBaseType();  // Returns "Array"
```