>Group sorted list items.  Returns the number of groups.  The group and nextLine arrays will identify the groupings.  

## Syntax
```javascript
Roots.colect(list, compareFunc, sortColumns, first, nextLine, group)
```



## Parameter Values
| Parameter | Description                                                                                                                                                                                                                                                                                                                                                                                        |
| :-------- | :---------- |
| list | The dataset being grouped                                                                                                                                                                                                                    |
| compareFunc | User supplied compare function                                                                                                                                                                                                                                                                      |
| sortColumns | An array that contains the column numbers to group by                                                                                                                                                                                                                                                                      |
| first | An array pointing to the first element of the sorted dataset                                                                                                                                                                                                                                                                      |
| nextLine | An array containing index pointers to next dataset elements                                                                                                                                                                                                                                                                      |
| group | An output array whose elements will point to the the start of each group                                                                                                                                                                                                                                                                      |
