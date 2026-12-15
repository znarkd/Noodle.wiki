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

| Number | Category | Item |
| :-------- | :---------- | :------------ |
  | 9 | Mineral | Quartz |
  | 1 | Vegetable | Tree |
  | 5 | Vegetable | Grass |
  | 2 | Animal | Bird |
  | 6 | Animal | Cat |
  | 7 | Animal | Dog |
  | 3 | Mineral | Diamond |
  | 4 | Vegetable | Flower |
  | 8 | Mineral | Ruby |

```javascript
let s = db.LineValue(6,e);  // s = "Dog"
let n = db.LineValue(1,1);  // n = "9"
```
