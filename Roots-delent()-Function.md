All FIRST,LNEXTL lines are removed from block.

DELENT also updates the value of NLINE.

Input   FIRST,LNEXTL  reflects  physical  block  line  sequence;  i.e. FIRST,LNEXT  was  generated via SEQLST.  Vacancies result at the bottom of block.

## Syntax
```javascript
Roots.delent(block, cpl, nline, first, nextLine)
```

## Parameter Values
| Parameter | Description                                                                                                                                                                                                                                                                                                                                                                                        |
| :-------- | :---------- |
| block | An array pointing to the start of the first list                                                                                                                                                                                                                    |
| cpl | An array pointing to the start of the second list                                                                                                                                                                                                                                                                      |
| nline | An array pointing to the start of the second list                                                                                                                                                                                                                                                                      |
| first | An array pointing to the start of the second list                                                                                                                                                                                                                                                                      |
| nextLine | An array containing index pointers to next dataset elements                                                                                                                                                                                                                                                                      |