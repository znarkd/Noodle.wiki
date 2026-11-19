>Generates a JSON string representation of the database for serialization and data exchange. Prior to generation, rows marked for deletion are removed, duplicate records are eliminated, stale table entries are cleaned up, tables are re-sorted, and table index values are recalculated.

## Syntax
```javascript
stringify()
```

## Parameter Values
None

## Example
```javascript
var output = ndl.stringify();
```
#### Sample output string
`
{"NoodleDatabase":{"name":"items","field":[{"cpl":2,"type":"B","name":"Seq","width":2},{"cpl":2,"type":"T","name":"Item","width":16,"tindex":3},{"cpl":5,"type":"E","name":"Space","width":5},{"cpl":1,"type":"T","name":"Category","width":9,"tindex":1},{"cpl":1,"type":"B","name":"Count","width":5}],"base":{"cpl":11,"nline":9,"block":"AAEACSAgICAgAwEAAgABICAgICABAQADAAMgICAgIAIBAAQABSAgICAgAwEABQAGICAgICADAQAGAAIgICAgIAEBAAcABCAgICAgAQEACAAIICAgICACAQAJAAcgICAgIAIB"},"table":[{"item":["Animal","Mineral","Vegetable"]},null,{"item":["Bird","Cat","Diamond","Dog","Flower","Grass","Quartz","Ruby","Tree"]}],"screen":[{"name":"Raw Data","columns":[{"field":"Seq"},{"field":"Item"},{"field":"Space"},{"field":"Category"},{"field":"Count"}]}]}}
`