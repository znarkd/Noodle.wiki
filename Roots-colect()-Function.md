>Group sorted list items.  Returns the number of groups.  The group and nextLine arrays will identify the groupings.  

## Syntax
```javascript
Roots.colect(list, compareFunc, sortColumns, first, nextLine, group)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| list | The dataset being grouped |
| compareFunc | User supplied compare function |
| sortColumns | An array that contains the column numbers to group by |
| first | First line of the sorted dataset |
| nextLine | Subsequent lines array |
| group | An output array whose elements contain the starting line of each group |
