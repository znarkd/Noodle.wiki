>Sort list items.  group and nextLine keep the new sort sequence.
>
>rank may also keep the sort sequence.  rank(i)=n; where n is the ith member of the sorted list.

## Syntax
```javascript
Roots.mrsort(list, compareFunc, sortColumns, group, nextLine, rank)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| list | The dataset to sort |
| compareFunc | Comparison function |
| sortColumns | Array of dataset columns to sort by |
| group | Working array.  It will point to the first line number in the sort after completion of the function. |
| nextLine | Subsequent line numbers array |
| rank | Optional sort representation array |