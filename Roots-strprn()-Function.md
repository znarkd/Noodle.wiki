>Prune by bit-string.  Entries for which bit string(block(field)) is on are entered in match/nextLine.  Non-matching entries remain in first/nextLine.
>
>First and nextLine are primed by the user prior to calling the function.

## Syntax
```javascript
Roots.strprn(block, cpl, field, string, first, nextLine, match)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| block | Uint8Array memory block |
| cpl | The width of a memory block line |
| field | Field definition array. The first element specifies the starting byte location. The second element specifies the length in bytes. |
| string | Uint8Array bit string |
| first | Starting line number (type Array) |
| nextLine | Subsequent line numbers array |
| match | Output as starting line number for matching entries (type Array) |