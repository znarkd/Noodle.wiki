>All block lines associated with first/nextLine are processed.
>
>For each line, idxmap() stores a 1 in map[block[field]] provided that block[field] is not equal to zero.
>
>The user initializes map.
## Syntax
```javascript
Roots.idxmap(block, cpl, field, first, nextLine, map)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| block | Uint8Array memory block |
| cpl | The width of a memory block line |
| field | The field location of a number to test |
| first | Starting block line number |
| nextLine | Array of next block line numbers |
| map | Storage array for map values |