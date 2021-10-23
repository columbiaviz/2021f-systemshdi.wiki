### Instructions


Use the following template and add your review at the bottom of the page.

As a reminder, you are free (and encourage!) to discuss with classmates. about the readings.

```
## YOUR UNI: YOUR NAME

What technical reasons make columnar engines broadly applicable for data interfaces?

Consider the query `SELECT sum(a) FROM data WHERE b > ?`, where `?` is some number.
When would late materialization be a net benefit?  A net loss?

Describe another query property where late materialization may or may not have a benefit?

What assumptions of the workload in BlinkDB are also leveraged in columnar engines?
```

# Reviews

## hp2565 Haoran Pu

- Q1: In general, the data retrieval of a query is O(mn), where m is column size and n is the length of the column. When m << n which is the most inquiry case, column-based optimization where we provider faster complexity on n (contingent block for a column with length n) will be much preferable for row-based which is optimized on m (contingent block for a record with dimension m).
 - Q2: Assuming there is a virtual ID for sorted column B, then this is a net benefit com compared with record-retrieval sum operation (O(n) speed complexity for retrieving record and O(1) space complexity for storing the intermediate value): we can perform a binary search on the starting point - ending point of the block of virtual id, and then perform an efficient sum operation. In such a case, we have O(log(n)) speed complexity and O(1) storage complexity which means a significant speed boost.
 - Q3: When the query's comparison is not a well-ordered operation (e.g name begin with "a" and end with "w") and we have a large number of qualified rows, then the late materialized technique needs to construct a large intermediate list of ids for further processing which may cause out of memory issue.
 - Q4: two aspects:
    - The first is the recognition of compressing columns into distinct values, which is applied in C-Store.
    - The second is the stratification for sampling (creating blocks for each distinct values), which is applied with a similar concept in VectorWise.

