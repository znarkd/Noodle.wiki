>Revise a database row's column value.  Rows (lines) and columns are numbered, starting with 1.

## Syntax
```javascript
PutLineValue(val, line, bfi)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| val | The value to store |
| line | Line number (row) in the database |
| bfi | Field index (column number) |

## Example

Suppose we are working with a database with the following data:

| _element_ | Number | Category | Item |
| ---- | :-------- | :---------- | :------------ |
| 1 | 9 | Mineral | Quartz |
| 2 | 1 | Vegetable | Tree |
| 3 | 5 | Vegetable | Grass |
| 4 | 2 | Animal | Bird |
| 5 | 6 | Animal | Cat |
| 6 | 7 | Animal | Dog |
| 7 | 3 | Mineral | Diamond |
| 8 | 4 | Vegetable | Flower |
| 9 | 8 | Mineral | Ruby |

```javascript
let s = db.LineValue(6,3);  // s = "Dog"
db.PutLineValue("Fish",6,3);
s = db.LineValue(6,3);      // s = "Fish"
```
