>All first/nextLine lines are removed from block.  
>The delent function also updates the value of nline.
>Input first/nextLine reflects physical block line sequence; i.e. first/nextLine >was generated via [seqlst](https://github.com/znarkd/Noodle/wiki/Roots-seqlst()->Function).  Vacancies result at the bottom of block.

## Syntax
```javascript
Roots.delent(block, cpl, nline, first, nextLine)
```

## Parameter Values
| Parameter | Description                                                                                                                                                                                                                                                                                                                                                                                        |
| :-------- | :---------- |
| block | An array pointing to the start of the first list                                                                                                                                                                                                                    |
| cpl | Block's width in number of bytes                                                                                                                                                                                                                                                                      |
| nline | The number of block lines                                                                                                                                                                                                                                                                      |
| first | An array pointing to the start of the list                                                                                                                                                                                                                                                                      |
| nextLine | An array containing index pointers to next dataset elements                                                                                                                                                                                                                                                                      |