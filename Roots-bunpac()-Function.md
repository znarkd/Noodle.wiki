>Unpacks and returns the binary integer stored within block at field

## Syntax
```javascript
Roots.bunpac(block, field)
```



## Parameter Values
| Parameter | Description                                                                                                                                                                                                                                                                                                                                                                                        |
| :-------- | :---------- |
| block | The memory block that stores the number.  Block must be of type Uint8Array.                                                                                                                                                                                                                      |
| field | A field definition array.  The first element specifies the starting byte location.  The second element specifies the length in bytes.  Length must be at least 1 and no greater than 4.                                                                                                                                                                                                                                                                      |
