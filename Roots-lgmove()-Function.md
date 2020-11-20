>The lgmove function moves data within block from the source field to the destination field.  The cpl value is used by lgmove to advance the two field definitions between each of the nline moves.
>
>Inequalities in field width are satisfied with the pad-byte value.  Pad may be omitted.  The function uses zero (0x00) as a default pad value.

## Syntax
```javascript
Roots.lgmove(block, cpl, nline, sfld, dfld, pad)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| block | Uint8Array memory block |
| cpl | Block's line width in number of bytes |
| nline | The number of block lines |
| sfld | Source field definition array. The first element specifies the starting byte location. The second element specifies the length in bytes. |
| dfld | Destination field definition array. The first element specifies the starting byte location. The second element specifies the length in bytes. |
| pad | Optional padding byte |