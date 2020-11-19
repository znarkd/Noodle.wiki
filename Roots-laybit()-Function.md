>Generate field definitions by scanning bitString.  Each output field points to a sub-string of bitString containing concatenated ones.
>
>Returns the number of output fields.

## Syntax
```javascript
Roots.laybit(bitString, bpl, fields)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| bitString | Uint8Array bit string |
| bpl | The width of the bit string in bits |
| fields | output array of field definitions |
