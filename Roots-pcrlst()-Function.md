>For each block line of first/nextLine, pack the floating point number rnum into the block position indicated by field.

## Syntax
```javascript
Roots.pcrlst(rnum, block, cpl, field, first, nextLine)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| rnum | The floating point number to store |
| block | Uint8Array memory block |
| cpl | The width of a memory block line |
| nline | The number of block lines |
| field | A field definition array. The first element specifies the starting byte location. The second element specifies the length in bytes. |
| first | Starting line number (type Array) |
| nextLine | Subsequent line numbers array | 