When working with tabular data, it is very often more economical to represent a data sort with a [list](https://github.com/znarkd/Noodle/wiki/List-Processing-Structures) than it is to physically rearrange the data.

Consider the following data set

>| *element* |Category|Item|
>|:-:|---|---|
>| *1* |Vegetable|Tree|
>| *2* |Animal|Bird|
>| *3* |Mineral|Diamond|
>| *4* |Vegetable|Flower|
>| *5* |Vegetable|Grass|
>| *6* |Animal|Cat|
>| *7* |Animal|Dog|
>| *8* |Mineral|Ruby|
>| *9* |Mineral|Quartz|

### The sorting algorithm

The calling process should allocate two arrays for storing the sort results, group and nextLine.  The length of each array matches the length of the data set.

The sorting algorithm starts by determining natural groupings found within the data set.  Each group represents a sorted run of adjacent data set rows.



The best case is that there is only one grouping; i.e. the data was already in sort order.  At worst case, the number of groups equals the number of rows in the data set.
Experience has shown that the first, best case is much more likely than the latter.

### A JavaScript implementation
```javascript
// Sort list items.  group and nextLine keep the new sort sequence.
//
// rank may also keep the sort sequence.
// rank[i]=n; where n is the ith member of the sorted list.
//
// list = The list to sort
// compareFunc = Comparison function
// sortColumns = the list columns to sort by

Roots.mrsort = function(list, compareFunc, sortColumns, group, nextLine, rank) {
  var count;
  if (typeof list.length === "function")
    count = list.length();
  else
    count = list.length;
  if (count <= 0)
    throw "Roots.mrsort: Bad input!";

  // Only one item in list?
  if (count === 1) {
    group[0] = 1;
    nextLine[0] = 0;
    if (rank === undefined)
      return;
    rank[0] = 1;
    return;
  }

  var i, a, b, last, g, ngroup, pair, npair;

  ngroup = group[0] = 1;
  g = nextLine[0] = 0;

  // Determine the natural groupings

  for (a = 0, b = 1; b < count; ++a, ++b) {

    if (compareFunc(list, b, a, sortColumns) < 0) {

      // New group
      group[++g] = b + 1;
      nextLine[a] = 0;
      ++ngroup;
    }

    // Same group
    else
      nextLine[a] = b + 1;
  }
  nextLine[a] = 0;

  // Merge Phase

  for (npair = Math.floor(ngroup / 2); npair > 0; npair = Math.floor(ngroup / 2)) {

    g = -1;

    // Merge group A with group B
    for (pair = 0; pair < npair; ++pair) {
      a = group[++g];
      b = group[++g];

      // Initial compare
      if (compareFunc(list, b-1, a-1, sortColumns) < 0) {

        // b is the 1st member of a new group
        group[pair] = b;
        last = b;
        b = nextLine[b - 1];

        // No more B?  Append the rest of A
        if (b === 0) {
          nextLine[last - 1] = a;
          continue;
        }
      }

      // A is the 1st member of a new group
      else {
        group[pair] = a;
        last = a;
        a = nextLine[a - 1];

        // No more A?  Append the rest of B
        if (a === 0) {
          nextLine[last - 1] = b;
          continue;
        }
      }

      // More line compares

      for (;;) {

        // Append b to an established group
        if (compareFunc(list, b-1, a-1, sortColumns) < 0) {
          nextLine[last - 1] = b;
          last = b;
          b = nextLine[b - 1];

          // No more B?
          if (b === 0) {
            nextLine[last - 1] = a;
            break;
          }
        }

        // Append A to an established group
        else {
          nextLine[last - 1] = a;
          last = a;
          a = nextLine[a - 1];

          // No more A?
          if (a === 0) {
            nextLine[last - 1] = b;
            break;
          }
        }
      }

    } // Next group pair

    // Reset ngroup for the next pass

    // There was an unused group.  Add the odd group to new groups.
    if (ngroup % 2 != 0) {
      group[npair] = group[ngroup - 1];
      ngroup = npair + 1;
    }

    // The groups paired evenly
    else
      ngroup = npair;

  } // Next pass for merge process

  // Derive table item rankings (optional)

  if (rank === undefined)
    return;

  for (a = group[0], i = 0; a != 0; a = nextLine[a - 1])
    rank[i++] = a;
}
```
