>Generates a JSON string representation of the database for serialization and data exchange. Prior to generation, rows marked for deletion are removed, duplicate records are eliminated, stale table entries are cleaned up, tables are re-sorted, and table index values are recalculated.

## Syntax
```javascript
stringify()
```

## Parameter Values
None

## Example
```javascript
var output = ndl.stringify();
```
