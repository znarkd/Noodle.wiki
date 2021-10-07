> Remove rows from a dataset.
>
> **Only implement this override if the data source is not an array.**

## Syntax
```javascript
RemoveRows = function(firstLine, nextLine) { ... }
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| firstLine | The first line (row) to remove  |
| nextLine | Subsequent lines |

## Example
```javascript
// Remove lines identified by the  list
for (var line = firstLine; line > 0; line = nextLine[line - 1]) {
  // code to remove the line
}
```