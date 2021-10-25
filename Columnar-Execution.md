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

## yt2448: YY Teng
 
**What technical reasons make columnar engines broadly applicable for data interfaces?**
 
1. Efficiency for transferring data from storage to CPU, by querying only the columnar attributes needed, rather than entire rows with unneeded attributes. 

2. Tables are getting “fat”, which means there are increasingly many attributes, and one query likely only needs a small number of them.

3. To get the data needed for each query, the number of records significantly greater than the number of attributes is more common, especially in analytic applications. 
 
 
**Consider the query `SELECT sum(a) FROM data WHERE b > ?`, where `?` is some number. When would late materialization be a net benefit?  A net loss?**
 
Filtering “b” > ? is a net benefit. In C-Store architecture, the same attribute has a group of columns sorted in different orders. Assuming there is a projection of the “b” column sorted by its values from smallest to largest, then it is very inexpensive to pick out the “?” value, and select all the rows greater than “?” value.
 
Select “a” attribute column with Virtual ID matching filtered “b” attribute column is also net benefit.  Doing sum of the selected “a” column values is also net benefit since the operation is done within the “a” column. 
 
A net loss scenario might be if a tuple is being updated in either attributes “a” or “b”. Because the system would need to create pending updates columns for “a” or “b”. The pending updates columns contain all the values of two columns, not just that one tuple being updated. 
 
**Describe another query property where late materialization may or may not have a benefit?**

Arithmetic operations between columns may or may not work well with late materialization depending on the system design, for example ‘SELECT a+b FROM data where b>? ‘.
 
As described in 4.6. If the system takes intermediate materialization to compute the a+b values, the process is a net loss, because the process needs to create an intermediate result column iteratively on every “a” and “b” values. This process defeats the purpose of late materialization.
However, if the system takes a column grouping approach rather than an intermediate materialization approach, this process can be of net benefit. “a” column and “b” column are joined by grouping the two columns as a column-group, the “a+b” operation is only computed at the end during the late materialization step on one go. 
 
**What assumptions of the workload in BlinkDB are also leveraged in columnar engines?**
 
It assumes the queries identified by the optimizer push to the BLU engine are primarily operations within a single column.  It also assumes the workload for frequency partitioning is benefited from the columnar architecture, because the process requires frequent reorganization of the column data, and compression for multiple pages. The columnar reorganizing and compressing is made efficient by operating within the column on tight for-loops.

## sc4917 : Sam Coburn
 The main technical aspect which makes columnar engines broadly applicable for data interfaces is their method of physically storing the database. As intuited by their name, columnar engines split the database into its columns and store each of them separately in memory, allowing for access to columns on a singular basis. The approach improves performance when compared to row-based partitioning on a database, allowing for users to perform queries on singular attributes without needing to access all attribute data for an entry.  

Late materialization would be considered a net benefit in the context of the given query, as the query is related to individual columns which can be accessed separately and then compared. For this query in particular, selecting items from their individual columns would be the operation for which late materialization is a net benefit. In the case this query is used to update values within the database, late materialization would be a net loss. For instance, overwriting operations within the CStore architecture are not supported directly; overwriting is implemented by deletions followed by insertions. Because of this overwriting structure, the use of late materialization in this aspect of the query would result in a net loss.

Another query operation which benefits from late materialization would be a comparison operation as seen in the provided query. Since the columnar engine is only observing one column at a time, the values within a column can be checked in comparison to a given value and filtered accordingly. An operation of this sort would be much more difficult in an early materialization architecture, like if the necessary values were sorted into tuples.

The primary assumption of the BlinkDB workload which relates to the parallel structure of the database. Because of this, the BlinkDB architecture assumes the large majority of the queries it handles would consider single columns at a time. The columnar engine structures also make the same assumption, since creating a columnar engine for other operations would hamper performance and be pointless.

## zl2891: Charlotte Li

Q1. columnar engines are broadly applicable for data interfaces because of its advantage in accessing large amounts of data records with respect to a few attributes. Due to this advantage, columnar engines perform well with analytic interfaces that perform operations such as aggregation and statistical analysis on large amounts of data. 

Q2. In this particular query, both selection and aggregation are performed on data. Late materialization is beneficial in the case that there are not a lot of entities that satisfy the predicate, in which case unnecessary generation of tuples and memory bandwidth are saved. Moreover, if the b attribute is compressed using RLE, tedious decompression is also saved due to late materialization, which improves performance. However, in the case that there is a large amount of positional intermediate data generated from selecting particular rows in b, later materialization might be more costly than constructing tuples early on. It is unclear the particular threshold in which late materialization starts to perform worse than early materialization. 

Q3. A general query property that makes late materialization not as optimal is queries that involve many more than a few columns whether in selection or aggregation. Since late materialization mostly optimizes the memory used and in term optimizes the transfer process, having many more columns in a query requires encoding and computation of many possible intermediate positional data which will both take up memory space and slow down the performance. Thus the number of attributes manipulated in a query would impact whether late materialization should be used or not. 

Q4. There are a few assumptions about the database workload that are underlying in the BlinkDB paper and the columnar engines paper. 
1. One assumption is that most workload with the databases would be read access based since both columnar and BlinkDB optimize read efficiency as well as scalable analytics based on the data read. This then doesn’t completely fit into a workload such that constant data writing and rewriting is needed. 
2. Another assumption for both BlinkDB and the columnar engines is that the data being operated on would be in tabular format, which is that rows are independent of each other. Moreover, they also assume that operations on data are mostly dependent on a single or a few columns of data among a large database with an increasing number of data attributes.

## sl4922: Su Li

1. Columnar engines can ignore unnecessary data when doing data analytics. It saves time on extracting, decompressing, operating on regular column and operating on sorted column by only looking at the necessary columns. Therefore the data interface can respond faster, especially on table with many columns. 

2. Late materialization is scanning each column and materialize at the very end/when necessary. 
- Since we are only taking the aggregation (sum) of column a, it is beneficial to not to use/join other attributes in the table. 
- In the case of compressed data, when the data is compressed, late materialization means less decompression (since it only needs to decompress the related data columns, instead of the full tuple).
- since late materialization is basically exploiting the benefit of columns before materialization, it can also benefit from scanning through fix-width column b, find the valid fields' virtual ID and use virtual ID to look up data in column a.


3. Late materialization does not have a benefit when the query specified "join" since it has to materialize to join on the specified field, then filter.
```
SELECT Fruit.price, Farm.location, Map.cordinates
FROM Fruit
LEFT JOIN Farm on Farm.id = Fruit.FarmID
LEFT JOIN Map on Farm.location = Map.location
WHERE Fruit.name = "orange" or Farm.location = "CA"
```
In this case, you have to form tuples to perform 2 left joins, then filtering. You cannot filter before join since you have a "OR" condition and filtering early will remove valid data.


4. BlinkDB assumes data columns are stale. Columnar engines also made that assumption since it is expensive to update data in a columnar engine by updating each individual columns. In cases like C-store, update are done through either deletion-then-insertion or enforcing a lock. In MonetDB, update are temporarily stored in update columns. In VectorWise, they have to use Positional Data Tree to handle update. (However, PDT is expensive when inserting and deleting.)

## kg2949: Kevin Gao

What technical reasons make columnar engines broadly applicable for data interfaces?

It’s noted that columnar interfaces have faster access under certain circumstances than traditional row-at-a-time data interfaces. Specifically, it’s noted that for very small data queries (a few values) and for very large data queries (when transfer time becomes greater than seek times), columnar engines tend to outperform row-based engines. Additionally, columnar engines tend to take less work to access most non-mid-sized data queries, since columnar access can read data from a column location instead of locating an entire row and then discarding additional (unused) data. 

Consider the query `SELECT sum(a) FROM data WHERE b > ?`, where `?` is some number.
When would late materialization be a net benefit?  A net loss?

Late materialization shows a benefit in situations where the underlying data set in question does not need to be operated upon and contains relatively few columns (and/or is a fixed-width dataset). This enables late materialization to operate on its columns separately, which leverages the optimizations of columnar interfaces. Additionally, late materialization has a benefit when operating on data with relatively small predicates (such as only one where condition), since then the database system needs to only load one column in for analysis, which leverages the speed and optimizations of columnar systems. However on the other hand, if one is operating on very specific queries (with multiple ‘where’ conditions, or if the dataset is variable width, then many of the optimizations in late-materialization are lost as lots of intermediate data states are created which eat away the optimizations of late materialization. 

Describe another query property where late materialization may or may not have a benefit?

Late materialization could also be weaker when pulling the totality of a dataset that is very wide (many columns) but is relatively shallow (few rows). In particular, this could end up being inefficient if there is no predicate on the data, since then there would be many intermediate states that need to be aggregated by the columnar storage system, while a traditional wide (row-based) storage could just read all data at once and immediately output. A more abstract example that might only apply to C-Store, but it feels like a late-materialization plan when one accesses data right after its removed from cache and moved to ROS and attempts to write to it would involve unnecessarily compressing and uncompressing data while a traditional system would be able to avoid extra work. 


What assumptions of the workload in BlinkDB are also leveraged in columnar engines?
One assumption appears to be that both BlinkDB and Columnar engines are optimized for performance for relatively narrow (but long) datasets (few columns but many rows). Additionally, both systems are built under the assumption that the data is of a size that is too large to fit into one driver (and as such, late materialization and columnar access would generally result in lower single-driver utilization as compared to the traditional row-access and discard model, BlinkDB solves this problem by sampling data). Additionally, they’re both built to operate on multithreaded environments, where performance can be gained by increasing bandwidth efficiency. 

## jat2164: Jeff Tao

**What technical reasons make columnar engines broadly applicable for data interfaces?**

In contrast to OLTP workloads, which typically require random access to specific rows and may both read and write rows, OLAP workloads typically access a large number of the rows in a table and perform some aggregation over them, and do not frequently modify data. Columnar engines are preferable for this use case because they can construct read-optimized projections ahead of time, making sorting and aggregation faster, without needing to worry about writes incurring projection maintenance overhead. Furthermore, column engines can leverage the fact that OLAP workloads may have high column dimensionality and typically prefer to retrieve subsets of the columns in a row, making tuple reconstruction efficient compared to fetching full rows.

**Consider the query `SELECT sum(a) FROM data WHERE b > ?`, where `?` is some number.
When would late materialization be a net benefit?  A net loss?**

Late materialization trades off materialization of all of the tuples in a table (for a given column set) for materialization of intermediate position lists and performing tuple reconstruction operations via position intersection. If the number of filter columns is high, and selectivity is low, late materialization will not sufficiently decrease the end number of tuples constructed and the overhead of processing position lists will outweigh constructing the full set of tuples in the first place. For this simple query, late materialization is likely to be a net benefit, as the selection will produce a single position list when processing column `b` and perform a single tuple reconstruction on `a`.

**Describe another query property where late materialization may or may not have a benefit?**

As mentioned above, late materialization is a bad trade off when the number of filter columns is high and the query predicate selectivity is low. An example query, assuming that all columns are of integers, might be something like `SELECT sum(d), sum(e), sum(f) where a > 0 AND b > 0 AND c > 0`. For such a query, it might be easier to eagerly materialize the full set of tuples `(a, b, c, d, e, f)` for each row before processing filter predicates.

**What assumptions of the workload in BlinkDB are also leveraged in columnar engines?**

Both techniques perform better when the set of columns to be queried on is known before query run time. BlinkDB is dependent on the predictability of Query Column Sets, producing multiple stratified samples depending on how likely a one or more columns is likely to be queried on. Similarly, to process a query efficiently, a columnar engine must have a corresponding projection.

## cc4651 Chuhui Chen 
Q1.Data interface does not interest in a single record. It aims to process columns in a group of records. 

Q2. it should be a net benefit since the where clause will eliminate unwanted records before the materialization and the sum of ‘a’.

Q3. select b from B where b > ? will not benefit from late materialization since the query only interests in one column. Where does the filtering happen does not matter. 

Q4. They are both suit for analytical purpose which means user interest in particular columns rather than records. In this case, query prediction and 
C-store make sense. In a row-oriented system,  there is reason to make prediction or store multiple copy because we will have everything if the query contains aggregation. 


## hz2653: Hazel Zhu

What technical reasons make columnar engines broadly applicable for data interfaces?

Columnar engines partition a database into a collection of individual columns and store them separately. They are are broadly applicable for data interfaces because it allows queries that scan or aggregate over only a few columns of a table to access just the columns needed for such queries, saving the cost for reading the extraneous attributes. 


Consider the query `SELECT sum(a) FROM data WHERE b > ?`, where `?` is some number.
When would late materialization be a net benefit?  A net loss?

For this particular query that only requires access to two columns, late materialization would be a net benefit if the query is sufficiently selective. Specifically, intermediate data generated does not take much space such that the cost saved from constructing row-tuples is outweighed by the additional cost required for the materialization of intermediate data. The scenario above may happen for non-selective queries or for big data, in which case late materialization would become a net loss. 


Describe another query property where late materialization may or may not have a benefit?

Another query property where late materialization is not a benefit would be accessing a lot of attributes for a few records.  For example, if the query is to access all the attributes for a single record, the traditional row-oriented database would only need to seek once to access the record which is stored contiguously, while late materialization would require various intermediate data to be generated before being joined together. 


What assumptions of the workload in BlinkDB are also leveraged in columnar engines?

One assumption is that the set of columns used by queries are stable over time, as BlinkDB would require such stability to show that the past history is a good predictor for the future workload, while columnar engines would require such stability to decide which columns will be grouped together at loading time for more efficient performance.

## cee2130: Carlos Eguiluz Rosas

Q1. With data interfaces, we expect the user to frequently interact with the interface and, because such interactions equate to queries, the database will be queried frequently, possibly over a large subset of data. If those queries require multiple records to be found over multiple columns (e.g. to perform some aggregation), then the seek time for column-stores will be low - relatively lower than that of row-stores - since it avoids "interacting" with fields that are not relevant to the query which results in (small) fixed-sized loads, easier compression, and faster transactions that ultimately benefit end-users in the form of "seamless" experience. If those queries require records from one column, then column-stores can provide faster results by nature of their architecture.

Q2. Let's assume there are at least 2 fields in the data table. In this query, the predicate involves one column (i.e. data.b). After applying the predicate, late materialization grants us an intermediate result that is a position list containing the position of the qualifying tuples which will be used to get the select data.a values. For this particular query, late materialization would be a net benefit since obtaining the filtered results (of sized size) only requires us to operate with single values as opposed to tuples containing multiple values (one value per field). A net loss can occur, for example, the predicate is "not restrictive on many attributes within a tuple, or if joins are involved.

Q3. Consider a modified version of the query above. `SELECT sum(a) FROM data WHERE b>? and c>? and d>? and e>?`, where ? is some number. As mentioned above, if the query's predicate is not restrictive (i.e. not range-bounded) on many attributes (3 in this case), then late materialization is a net loss. The reason is that the column-store will have to perform a seek operation per attribute, which may involve iterating over columns of the same length. If the attributes were restrictive, then, because the columns are sorted, a sub-operation like 10 > b > 20 would end once a value like b=21 is found. In this query, however, the sub-operation won't stop until it reaches the last value of the intermediate result.

Q4. (1) Using small subsets of the data to perform fast queries. (2) Maintaining a sample of the (meta)data in memory to perform subsequent operations. Columnar engines operate on single column values at a time (as opposed to tuples) and pass on a list of "virtual IDs" pointing to the indices of the column values. BlinkDB operates and maintains a multi-dimensional stratified sample of the original data over time.

## cab2299: Ciaran Beckford

Data Interfaces generally present information by reading data that has already been written to the system. Some operations on the interface may require write operations but read operations are overwhelmingly more likely. Columnar engines are “read-optimized” and are really good at executing aggregation queries over large datasets. Furthermore, by saving data in columnar formats, the engine doesn’t need to waste computational time scanning data attributes if they don’t end up in the final visualization. The columnar format also allows for data of the same type to be grouped together, which improves data compression, making visualization systems able to scale with larger datasets.  

Late materialization would be a net benefit in the cases where “b>?” significantly reduces the search space. For example, if b is some attribute like salary and the ? is a high figure, the number of people with very high salaries greater than b will be very low, and late materialization would be a net benefit. However if ? is very low, like b>1, then there are likely to be so many tuples that would be needed to be materialized. 

Late materialization on a singular column will have high performance as the system can utilize the column cache which has not been “polluted” with data from other irrelevant attributes. 

BlinkDB utilizes QCS (query column sets) which are by definition “stable over time”. Columnar engines are read-heavy and need to provide stable reads. C-Store encodes the data with timestamps to enforce “snapshot isolation”. Then by having the query choose a timestamp other than the most recent update, the system can return the correct and uncorrupted results. 

## awy2108: Alex Yao

What technical reasons make columnar engines broadly applicable for data interfaces?

Columnar engines are applicable to data interfaces for their naturally applicable data format. Oftentimes, data interfaces only view small sets of attributes. Consider simple graphs produced in Python Pandas displaying graphs of certain columns on each axis. The user indexes on certain columns (a projection operator) and sometimes computes aggregate functions at different granularities (group by). A columnar database minimizes the materialization overhead and computation time for retrieving individual columns and applying these aggregates, improving the overall performance of a data interface pipeline.

Consider the query `SELECT sum(a) FROM data WHERE b > ?`, where `?` is some number.
When would late materialization be a net benefit?  A net loss?

It appears this query performance will vary by the selectivity of the selection predicate. In the case where a majority of the tuples pass through the filter, late materialization could be beneficial. In this case, the execution engine saves on the storage space for a majority of tuples, can leverage simple compression and encoding schemes for the intermediate bit-vector, and benefits from parallel execution. However, if only a handful of tuples pass the filter, a traditional pull based execution engine could be more performant. For the top level groupby, the next() operation returns only a handful of tuples and can perform the aggregate, removing the need for extra space after a scan. 

Describe another query property where late materialization may or may not have a benefit?

Late materialization might perform interestingly in the context of data level parallelism. We already know it works well for instruction level parallelism (SIMD), but these days modern query execution engines should leverage multiple threads for best performance. If we were to try and implement late materialization in such a system, there are concerns with false sharing and thread synchronization. In a pull based system, we could imagine each thread “owning” the data it operates on. However, in late materialization, multiple threads could be reading the same data and need to write to overlapping areas in BATs. I have not completely thought through the design in both cases, but it is an interesting area not explored by the reading.

What assumptions of the workload in BlinkDB are also leveraged in columnar engines?

Perhaps the most significant assumption in both these systems is an OLAP workload. The primary optimization factor is fast execution on a (usually) static database. Updates themselves to BlinkDB require recomputation of samples, and in a columnar engine usually extra unoptimized logic is involved (e.g. C-stores second table).  


## sc4294: Shelly Cheng

Q1: Columnar engines allow databases to access just the columns needed to answer such queries, improving the performance of running analytic queries that perform scans and aggregates over larger portions of a few columns of a table. 

Q2: Late materialization delays the joining of columns into wider tuples. If the query is selective enough, late materialization will result in a net benefit.

Q3: If a query is conditioned on many attributes, such as `a > ?`, `b > ?`, `c > ?`. Then late materialization may not have a benefits, because it has to process a large intermediate "position" list. 

Q4: Data in the database is stable and predictable. Hard to update individual data entry.



## by2297: Ben Yang

Columnar engines are broadly applicable for data interfaces because they allow users to store data by only the columns of the tables, allowing for greater peformance increases on tasks that don't require one to use the entire database. Only a couple of columns need to be selected and loaded, which obviously reduces amount of time taken to create a visualization.

Late materialization is when, during data selection, columns are not immediatly joined together into tuples. If we consider the given query for this question, it is immediatly similar to the SQL query described on page 245 in the reading, where all we have is a singular where clause attached to the query. In this particular scenario, memory bandwidth is not wasted since we do not ship more than the relevant "b" column type to the CPU, making an overall performance increase. Given my understanding of the reading, there is no way such a query could give an overall net loss when using late materialization.

A query with many WHERE clauses would cause late materialization to function poorly. If you had "WHERE b > ?, c > ?, d > ?" etc. for a large amount of variables, then late materialization would try to intersect large amounts of positional intermediate data, which is much more costly the constructing the tuples by themselves.

BlinkDB workloads are assumed to have data columns that are relatively stable and unchanging. This is similar to the assumption in columnar engines that it is very hard to change the data since individual columns must be updated one at a time (the namesake of "columnar").