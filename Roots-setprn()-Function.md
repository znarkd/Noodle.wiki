>The input list first/nextLine is split into 2 lists.  Members whose bitString(line) contains a "1" are moved to output sub-list match/nextLine.
>Members whose bitString(line) contains a "0" remain in first/nextLine.
>
>First and nextLine are primed by the user prior to calling the function.

## Syntax
```javascript
Roots.setprn(bitString, first, nextLine, match)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| bitString | Uint8Array bit string |
| first | Starting line number (type Array) |
| nextLine | Subsequent line numbers array |
| match | Output as starting line number for matching entries (type Array) |