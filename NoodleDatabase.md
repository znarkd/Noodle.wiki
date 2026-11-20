>Noodle's preferred database format that is stored as a JSON file.

**A sample NoodleDatabase file**

`
{"NoodleDatabase":{"name":"items","field":[{"cpl":2,"type":"B","name":"Seq","width":2},{"cpl":2,"type":"T","name":"Item","width":16,"tindex":3},{"cpl":5,"type":"E","name":"Space","width":5},{"cpl":1,"type":"T","name":"Category","width":9,"tindex":1},{"cpl":1,"type":"B","name":"Count","width":5}],"base":{"cpl":11,"nline":9,"block":"AAEACSAgICAgAwEAAgABICAgICABAQADAAMgICAgIAIBAAQABSAgICAgAwEABQAGICAgICADAQAGAAIgICAgIAEBAAcABCAgICAgAQEACAAIICAgICACAQAJAAcgICAgIAIB"},"table":[{"item":["Animal","Mineral","Vegetable"]},null,{"item":["Bird","Cat","Diamond","Dog","Flower","Grass","Quartz","Ruby","Tree"]}],"screen":[{"name":"Raw Data","columns":[{"field":"Seq"},{"field":"Item"},{"field":"Space"},{"field":"Category"},{"field":"Count"}]}]}}
`

## NoodleDatabase Members
| Member | Description |
| :----- | :---------- |
| name | The database name |
| field | An array of database field objects |
| base | Database object |
| table | Stores [tabular](https://github.com/znarkd/Noodle/wiki/The-Tabular-Data-Type) data objects |
| screen | An array of screen layout objects |

***

### field object
| Member | Description |
| :----- | :---------- |
| cpl | Specifies the number of bytes allocated to the field |
| type | The field's [data type](https://github.com/znarkd/Noodle/wiki/NoodleDatabase-dataType) |
| name | Field name |
| width | Specifies the column width used when editing the field |
| tindex | Required for T-Type fields. Specifies table number |
| decimals | Required for R-Type fields. Specifies the number of decimal places to display |

### base object
| Member | Description |
| :----- | :---------- |
| cpl | Specifies the number of bytes for each database row |
| nline | The number of rows in the database |
| block | The database which is stored in Base64 format |

### tabular data object
| Member | Description |
| :----- | :---------- |
| item | Array of table values |

### screen layout object
| Member | Description |
| :----- | :---------- |
| name | The screen name |
| header | An array of screen fields |
| columns | An array of screen fields |

### screen field object
| Member | Description |
| :----- | :---------- |
| field | A database field name  |
| width | Display width in pixels (optional) |
| number | The field value is a number (optional)  |
| summary | Sum field values (optional) |
| date | The field value is a date (optional) |
| protected | The field value may not be revised (optional) |
| hyperlink | The field value is a hyperlink (optional) |

***

## NoodleDatabase Methods
| Method | Description |
| :----- | :---------- |
| [AddField()](https://github.com/znarkd/Noodle/wiki/NoodleDatabase-AddField()-Method) | Add a field (column) to the database |
| Compare() | Compare field values |
| createDefaultScreen() | Create a default screen if none exist |
| [createField()](https://github.com/znarkd/Noodle/wiki/NoodleDatabase-createField()-Method) | Create a field object |
| DisplayErrorMessages() | Turn error alerts on or off |
| GetBaseName() | Returns the database name |
| GetFieldLabels() | Return field names in an array |
| GetDataType() | Return a field type |
| GetEditScreens() | Get the database's edit screens |
| length() | Return the number of rows (lines) in the database |
| LineValue() | Get a field value from the database |
| PruneValues() | Create a prune set |
| push() | Add a new line (row) to the database |
| PutLineValue() | Save a value to the database |
| RemoveRows() | Delete rows from the database |
| SetBaseName() | Rename the database |
| [stringify()](https://github.com/znarkd/Noodle/wiki/NoodleDatabase-stringify()-Method) | Convert the database into a text format for data exchange or saving