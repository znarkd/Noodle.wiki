>Noodle's preferred database format.

**A sample NoodleDatabase file**

{"NoodleDatabase":{"name":"items","field":[{"cpl":2,"type":"B","name":"Seq","width":2},{"cpl":2,"type":"T","name":"Item","width":16,"tindex":3},{"cpl":5,"type":"E","name":"Space","width":5},{"cpl":1,"type":"T","name":"Category","width":9,"tindex":1},{"cpl":1,"type":"B","name":"Count","width":5}],"base":{"cpl":11,"nline":9,"block":"AAEACSAgICAgAwEAAgABICAgICABAQADAAMgICAgIAIBAAQABSAgICAgAwEABQAGICAgICADAQAGAAIgICAgIAEBAAcABCAgICAgAQEACAAIICAgICACAQAJAAcgICAgIAIB"},"table":[{"item":["Animal","Mineral","Vegetable"]},null,{"item":["Bird","Cat","Diamond","Dog","Flower","Grass","Quartz","Ruby","Tree"]}],"screen":[{"name":"Raw Data","columns":[{"field":"Seq"},{"field":"Item"},{"field":"Space"},{"field":"Category"},{"field":"Count"}]}]}}


## Members
| Member | Description |
| :----- | :---------- |
| **name** | The database name |
| **field** | An array of database fields (columns) |
| **base** | Database attributes |


## NoodleDatabase Methods
| Method | Description |
| :----- | :---------- |
| [ApplyPrune()](https://github.com/znarkd/Noodle/wiki/Noodle-ApplyPrune()-Method) | Filter the dataset for specified prune sets |
| [BFI()](https://github.com/znarkd/Noodle/wiki/Noodle-BFI()-Method) | Returns field index |
| [CopyLine()](https://github.com/znarkd/Noodle/wiki/Noodle-CopyLine()-Method) | Copy a line within the columnar portion of a data view page |