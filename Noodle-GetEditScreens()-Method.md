>Returns an array of the currently existing edit screen objects.  Primes a new array if the input parameter screens is undefined.
>
>If a data source has defined a [GetEditScreens](https://github.com/znarkd/Noodle/wiki/Noodle-GetEditScreens()-Override) function,
>data view layouts are obtained from that function.
>
>Edit screen objects contain the following properties:
>
>* name - a string that contains the screen name
>* header - an array of field objects.  These fields will be displayed in the screen header.
>* columns - an array of field objects.  These fields will be displayed in the screen detail.
>
>Field objects contain the following properties:
>
>* field - a string that contains the field name
>* width - the display width to use for the field (optional)

## Syntax
```javascript
GetEditScreens(screens)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| screens | Array of screen objects |
