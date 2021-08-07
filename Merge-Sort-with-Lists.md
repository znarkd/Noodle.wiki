When working with tabular data, it is very often more economical to represent a data sort with a [list](https://github.com/znarkd/Noodle/wiki/List-Processing-Structures) then it is to physically rearrange the data.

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

We can examine the list to find that the first row in the sort is 2, followed by 6, followed by 7, followed by 3, etc.
With the list, we didn't need to physically rearrange our data in order to sort it.