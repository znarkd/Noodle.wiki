>Get a value from the database.
Lines and columns (fields) are numbered, starting with 1.


## Syntax
```javascript
GetValue(line, bfi)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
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
let n = db.LineValue(1,1);  // n = "9"
```
