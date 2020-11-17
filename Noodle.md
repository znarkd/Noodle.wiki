Use Noodle to construct dynamic data views of tabular data. It provides set-based data viewing and updates without SQL.

Noodle may be used with any array-like, iterable object.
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
Method | Description                                                                                                                                                                                                                                                                                                                                                                                        |
| :----- | :---------- |
| ApplyPrune | Filter the dataset for specified prune sets                                                                                                                                                                                                                                                                |
| BFI | Returns field index                                                                                                                                                                                                                                                                                                        |
| CopyLine | Copy a line within the columnar portion of a data view page                                                                                                                                                                                                                                                                                            |
| CopyPage | Copy a data view page                                                                                                                                                                                                                                                     |
| CreateNewLineOnPage | Append a new line in the columnar portion of a data view page                                                                                                                                                                                                                                                |
| CreateNewPage | Create a new data view page                                                                                                                                                                |
| DeleteLine | Mark data view columnar lines for deletion                                                                                                                                                                                                                                                     |
| DeletePage | Mark data view pages for deletion                                                                                                                                                                                                                                                                                         |
| EnterColumnar | Add a field to the columnar portion of a data view                                                                                                                                                                                                                                                                                                                            |
| EnterColumnarSum | Add a field sum to the columnar portion of a data view                                                                                                                                                                                         |
| EnterHeader | Add a field to the header portion of a data view                                                                                                                                                                                                                                                                                                        |
| EnterHeaderSum | Add a field sum to the header portion of a data view                                                                                                                                                                                                                                                                                                                                      |
| FieldCount | Returns the number of fields (columns) in the dataset                                                                                                                                                                                                                             |
| FieldName | Returns the name of a dataset field (column)                                                                                                                                                                                                                                                                                              |
| GenerateView | Generate a data view                                                                                                                                                                                                                                                                                                                                               |
| GetBaseType | Returns the dataset type; i.e. Array, NoodleDatabase, Object, etc.                                                                                                                                                                                           |
| GetDataType | Returns a dataset field's type                                                                                                                                                                                                                                                                   |
| GetEditScreens | Returns edit screen data from a data source                                                                                                                                                                                                                                                                                                                                                                  |
| GetValue | Get a value from the dataset                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| InitializeView | Initialize a data view                                                                                                                                                                  |
| LineCount | Returns the number of lines on a data view page                                                                                                                                                                                                                                     |
| LineSetInvert | Filter for the reverse of the currently applied prune set                                                                                                                                                                          |
| Locate | Find matching lines in a set                                                                                                                                                                                                                                                                                                                                       |
| MoveLines | Move dataset lines (rows)                                                                                                                                                                          |
| Nline | Returns the number of lines (rows) in the dataset                                                                                                                                                                                                                                                                                                             |
| OpenLine | Create a new line within the columnar portion of data view page                                                                                                                                                                                                                                                                                                                                                                                 |
| PageCount | Returns the number of pages in a data view                                                                                                                                                                                                                            |
| PageLineSeq | Add sequence numbers to the columnar portion of a data view page                                                                                                                                                                                                                                                                                    |
| PruneBracket | Create a prune set                                                                                                                                                                     |
| PutValue | Put a value into the dataset                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                              
| RecordCount | Returns the number of records (rows) represented by a Page, Line combination                                                                                                                                                                                                                                                                                                         |
| ResetPrune | Remove all prune sets.  Show all active rows.                                                                                                                                                                                                                                                                                                                                                                           |
| stringify | Create a JSON string representation of the dataset for data exchange or saving                                                                                                                                                                                                                                                                                                                                    |
| WhereIsField | Returns the location of a field within the current data view                                                                                                                                                                                                               |
| WriteCsvFile | Create a CSV file from the current data view                                                                                                                                                                                                                                                                                                            |
| XMLReport | Create an XML file that represents the current screen's data view                                                                                                                                                                                                                                                                                                                                           |

### Data Source Overrides
A custom data source may provide specific method implementations of functions used internally within Noodle.
| Override | Description |
|:-------- |:----------- |
| Compare | Compare dataset rows |
| GetDataType | Returns a column's type |
| GetEditScreens | Get data view layouts from the data source            |
| length  | Return the length of the dataset       |
| LineValue | Obtain a column value from the dataset |
| PutLineValue | Save a value to the dataset            |
| PruneValues | Create prune sets |
| push | Add a new row to the dataset
| RemoveRows | Remove rows from the dataset |
| stringify | Create a string representation of the dataset |
