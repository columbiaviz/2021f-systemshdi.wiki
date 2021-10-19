### Instructions


Use the following template and add your review at the bottom of the page.

```
## YOUR UNI: YOUR NAME

For the BlinkDB paper OR the Immens paper

* State the technical contributions.
* Describe its technical strong points: where does it shine?
* Describe its technical weak points -- when does it not help and why?
* How could this work be improved/extended?

Now compare the two papers

* What interface characteristics make approximation more applicable 
  than building data cubes (immens)?  ​Construct an example  
* What interface characteristics make data cubes more applicable 
  than building approximation?  ​Construct an example  
```


# Review

## hp2565 Haoran Pu

- Q1(Blink DB):
    - After reading the paper, I believe the main contribution is to design/implement a generic (the second most general level) approximate SQL engine where it has 100 times faster speed than the previous state-of-the-art engine.
    - Strong point: I really appreciate the fact that this engine takes optimization from almost a complete list of possibilities: query-column selection optimization, column binning and stratification, as well as muti-shard parallel process specification. Even without their empirical evaluation, I will still strongly believe this shall work. 
    - Weak point: I personally believe some of the technical specifications are not trivial but lack explanation, I really have a hard time internalizing why the second constraint form is the same as the first one under the Query Column Selection optimization section.
    - Improve: "clustering points with proximity" and then bucketing the points evenly really sounds like a two-level hashing problem where the first level is locality-sensitive hashing and the second level is any generic universal hashing function, where we can show optimal buckets given storage constraints. If the actual implementation of blink-db is not in this way, I would like to see the performance boost under the 2-level hashing criteria.

- Q2: three aspects
    - Dimensionality: curtailing any data-cube to 4 dimensions and pre-compute others shows an assumption that the input data is higher dimensional while on the other hand, blick-db's truncating data with higher occurrence assuming the number of rows are large enough to establish a well-behaved empirical probability distribution. This means immense works better on wide dataset while blink-db works better on datasets with deep depth.
   - Interactivity: dimension truncation in immense shows an efficient computation for interactive data visualization while blink db is quite unclear (shall we consider query columns of interactive querying separately because it is indeed different query, or count them as one during QCS selection optimization because they are under the same group of queries?)
  - Generalizability: blink-db's optimization is with less assumptions and preconditions than immense, where the number of bins is dependent on other factors such as visualization resolution. This means blink-dbs may be appropriate on other tasks such as scientific computing (deep learning) while immense constraints itself to visualization only.


