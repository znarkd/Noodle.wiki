>For all block lines of first/nextLine, block(field) is scanned for the substring contained within text(tfield).  Entries falling within the range are entered in match/nextLine.  Non-matching entries remain in first/nextLine.
>
>First and nextLine are primed by the user prior to calling the function.
>
>The scanpr function is case insensitive.

## Syntax
```javascript
Roots.scanpr(block, cpl, field, text, tfield, first, nextLine, match)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| block | Uint8Array memory block |
| cpl | The width of a memory block line |
| field | Field definition array. The first element specifies the starting byte location. The second element specifies the length in bytes. |
| text | The text substring to search for |
| tfield | Field definition array.  The location of the substring within text.
| first | Starting line number (type Array) |
| nextLine | Subsequent line numbers array |
| match | Output as starting line number for matching entries (type Array) |