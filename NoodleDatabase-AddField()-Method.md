>Create a new line within the columnar portion of a data view page.
>
> Adds a new field (column) to the dataset.


## Syntax
```javascript
AddField(newField)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| newField | field object |

## Example
```javascript
    ndl = new NoodleDatabase();
    let field = ndl.createField("1","T1","Category","12");
    ndl.AddField(field);
```
