Group sorted list items

## Syntax
```javascript
Roots.colect(data, compareFunc, sortColumns, first, nextLine, group)
```



## Parameter Values
| Parameter | Description                                                                                                                                                                                                                                                                                                                                                                                        |
| :-------- | :---------- |
| data | The data being grouped                                                                                                                                                                                                                    |
| compareFunc | User supplied compare function                                                                                                                                                                                                                                                                      |
| sortColumns | An array that contains the column numbers to group by                                                                                                                                                                                                                                                                      |
| first | An array pointing to the first element of the sorted data                                                                                                                                                                                                                                                                      |
| nextLine | An array containing pointers to next data elements                                                                                                                                                                                                                                                                      |
| group | An output array whose elements will point the the start of each group                                                                                                                                                                                                                                                                      |
