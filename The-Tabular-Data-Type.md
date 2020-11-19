Within a dataset, there are typically columns that can best be described as reference labels.  These columns contain values which are usually non-numeric.  They wouldn't be used as operands in a mathematical calculation.  A "reference label" can be a name, color, type, size, shape, or any word or string that might be used to further describe and identify a particular dataset row.  Quite often, the reference label values will repeat themselves over and over again within the dataset.

Reference label columns are good candidates for using the **tabular data type**.  Data stored as tabular consists of integer reference numbers that point to the various reference label values.  The reference strings are stored in a separate array of unique values.  Reference label arrays are kept in ascending sort order.  A dataset reference number of _n_ corresponds to the _nth_ element of its reference label array.

Consider the following sample data set
