>List processing techniques rank among the most significant tools for speeding up program execution.
Lists allow us to organize data without physically moving it.
They give us the capability to generate dynamic data views.
Use of the basic list structure allows us to greatly simplify the programming of set logic.


### The List Structure
Quite simply, the list structure consists of two integer arrays that represent row numbers in a dataset.
The elements of the first array contain starting row numbers.
In the second array, each element represents the next row in a set of rows.
A zero value signifies the end of a row set.

For example, in the list represented below, the first row is 3.  We move to the 3rd element of the Next array to find that the next row is 1.  We move to the 1st element of Next to find that the next row is 4, followed by 2, which is the last row in our set order.

| *element* |first|nextLine| 
|:-:|:-:|:-:|
| *1* |3|4|
| *2* | |0|
| *3* | |1|
| *4* | |2|

**It's important to note that the list structure should always be separate from your data structure.**  This separation of the list from the data structure allows a degree of flexibility that is unattainable with the classic textbook, linked list structure.

### Sorting
One of the primary uses of lists is to represent data sorts.
Noodle uses the Roots function [mrsort](https://github.com/znarkd/Noodle/wiki/Roots-mrsort()-Function) for creating sorted lists.
Here, we've sorted a sample dataset by the values of the Category and Item columns.
We can examine the list to find that the first row in the sort is 2, followed by 6, followed by 7, followed by 3, etc.
With the list, we didn't need to physically rearrange our data in order to sort it.