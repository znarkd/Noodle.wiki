>Use Noodle as an in-memory database for your JavaScript application. With it, one can construct dynamic data views of tabular data.
>Noodle provides set-based data retrieval and updates without SQL.
>
>Noodle may be used with any array-like object.

## Syntax
```javascript
var db = new Noodle(data, labels)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| data | The tabular data to work with |
| labels | Array of column labels (optional)|

### Example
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
```
## Noodle Methods
| Method | Description |
| :----- | :---------- |
| [ApplyPrune()](https://github.com/znarkd/Noodle/wiki/Noodle-ApplyPrune()-Method) | Filter the dataset for specified prune sets |
| [BFI()](https://github.com/znarkd/Noodle/wiki/Noodle-BFI()-Method) | Returns field index |
| [CopyLine()](https://github.com/znarkd/Noodle/wiki/Noodle-CopyLine()-Method) | Copy a line within the columnar portion of a data view page |
| [CopyPage()](https://github.com/znarkd/Noodle/wiki/Noodle-CopyPage()-Method) | Copy a data view page |
| [CreateNewLineOnPage()](https://github.com/znarkd/Noodle/wiki/Noodle-CreateNewLineOnPage()-Method) | Append a new line in the columnar portion of a data view page |
| [CreateNewPage()](https://github.com/znarkd/Noodle/wiki/Noodle-CreateNewPage()-Method) | Create a new data view page |
| [DeleteLine()](https://github.com/znarkd/Noodle/wiki/Noodle-DeleteLine()-Method) | Mark data view columnar lines for deletion |
| [DeletePage()](https://github.com/znarkd/Noodle/wiki/Noodle-DeletePage()-Method) | Mark data view pages for deletion |
| [EnterColumnar()](https://github.com/znarkd/Noodle/wiki/Noodle-EnterColumnar()-Method) | Add a field to the columnar portion of a data view |
| [EnterColumnarSum()](https://github.com/znarkd/Noodle/wiki/Noodle-EnterColumnarSum()-Method) | Add a field sum to the columnar portion of a data view |
| [EnterHeader()](https://github.com/znarkd/Noodle/wiki/Noodle-EnterHeader()-Method) | Add a field to the header portion of a data view |
| [EnterHeaderSum()](https://github.com/znarkd/Noodle/wiki/Noodle-EnterHeaderSum()-Method) | Add a field sum to the header portion of a data view |
| [FieldCount()](https://github.com/znarkd/Noodle/wiki/Noodle-FieldCount()-Method) | Returns the number of fields (columns) in the dataset |
| [FieldName()](https://github.com/znarkd/Noodle/wiki/Noodle-FieldName()-Method) | Returns the name of a dataset field (column) |
| [GenerateView()](https://github.com/znarkd/Noodle/wiki/Noodle-GenerateView()-Method) | Generate a data view |
| [GetBaseType()](https://github.com/znarkd/Noodle/wiki/Noodle-GetBaseType()-Method) | Returns the dataset type; i.e. Array, NoodleDatabase, Object, etc. |
| [GetDataType()](https://github.com/znarkd/Noodle/wiki/Noodle-GetDataType()-Method) | Returns a dataset field's type |
| [GetEditScreens()](https://github.com/znarkd/Noodle/wiki/Noodle-GetEditScreens()-Method) | Returns edit screen data from a data source |
| [GetValue()](https://github.com/znarkd/Noodle/wiki/Noodle-GetValue()-Method) | Get a value from the dataset |
| [InitializeView()](https://github.com/znarkd/Noodle/wiki/Noodle-InitializeView()-Method) | Initialize a data view |
| [LineCount()](https://github.com/znarkd/Noodle/wiki/Noodle-LineCount()-Method) | Returns the number of lines on a data view page |
| [LineSetInvert()](https://github.com/znarkd/Noodle/wiki/Noodle-LineSetInvert()-Method) | Filter for the reverse of the currently applied prune set |
| [Locate()](https://github.com/znarkd/Noodle/wiki/Noodle-Locate()-Method) | Find matching lines in a set |
| [MoveLines()](https://github.com/znarkd/Noodle/wiki/Noodle-MoveLines()-Method) | Move dataset lines (rows) |
| [Nline()](https://github.com/znarkd/Noodle/wiki/Noodle-Nline()-Method) | Returns the number of lines (rows) in the dataset |
| [OpenLine()](https://github.com/znarkd/Noodle/wiki/Noodle-OpenLine()-Method) | Create a new line within the columnar portion of data view page |
| [PageCount()](https://github.com/znarkd/Noodle/wiki/Noodle-PageCount()-Method) | Returns the number of pages in a data view |
| [PageLineSeq()](https://github.com/znarkd/Noodle/wiki/Noodle-PageLineSeq()-Method) | Add sequence numbers to the columnar portion of a data view page |
| [PruneBracket()](https://github.com/znarkd/Noodle/wiki/Noodle-PruneBracket()-Method) | Create a prune set |
| [PutValue()](https://github.com/znarkd/Noodle/wiki/Noodle-PutValue()-Method) | Put a value into the dataset |
| [RecordCount()](https://github.com/znarkd/Noodle/wiki/Noodle-RecordCount()-Method) | Returns the number of records (rows) represented by a Page, Line combination |
| [ResetPrune()](https://github.com/znarkd/Noodle/wiki/Noodle-ResetPrune()-Method) | Remove all prune sets.  Show all active rows. |
| [stringify()](https://github.com/znarkd/Noodle/wiki/Noodle-stringify()-Method) | Create a JSON string representation of the dataset for data exchange or saving |
| [WhereIsField()](https://github.com/znarkd/Noodle/wiki/Noodle-WhereIsField()-Method) | Returns the location of a field within the current data view |
| [WriteCsvFile()](https://github.com/znarkd/Noodle/wiki/Noodle-WriteCsvFile()-Method) | Create a CSV file from the current data view |
| [XMLReport()](https://github.com/znarkd/Noodle/wiki/Noodle-XMLReport()-Method) | Create an XML file that represents the current screen's data view |

### Data Source Overrides
A custom data source may provide specific implementations of functions used internally within Noodle.  If one is working with normal JavaScript arrays, these methods probably won't need to be implemented.  They exist to make Noodle available for use with more complex objects.
| Override | Description |
|:-------- |:----------- |
| [Compare()](https://github.com/znarkd/Noodle/wiki/Noodle-Compare()-Override) | Compare dataset rows |
| [GetDataType()](https://github.com/znarkd/Noodle/wiki/Noodle-GetDataType()-Override) | Returns a column's type |
| [GetEditScreens()](https://github.com/znarkd/Noodle/wiki/Noodle-GetEditScreens()-Override) | Get data view layouts from the data source |
| [length()](https://github.com/znarkd/Noodle/wiki/Noodle-length()-Override)  | Return the length of the dataset |
| [LineValue()](https://github.com/znarkd/Noodle/wiki/Noodle-LineValue()-Override) | Obtain a column value from the dataset |
| [PutLineValue()](https://github.com/znarkd/Noodle/wiki/Noodle-PutLineValue()-Override) | Save a value to the dataset |
| [PruneValues()](https://github.com/znarkd/Noodle/wiki/Noodle-PruneValues()-Override) | Create prune sets |
| [push()](https://github.com/znarkd/Noodle/wiki/Noodle-push()-Override) | Add a new row to the dataset |
| [RemoveRows()](https://github.com/znarkd/Noodle/wiki/Noodle-RemoveRows()-Override) | Remove rows from the dataset |
| [stringify()](https://github.com/znarkd/Noodle/wiki/Noodle-stringify()-Override) | Create a string representation of the dataset |
