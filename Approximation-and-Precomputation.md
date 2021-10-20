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

## sc4917 : Samuel Coburn

For this portion of the review, I will be focusing on the imMens paper. The paper’s main technical contribution is to address the inadequacies of data visualizers (at the time of writing) when observing enormous data sets by altering the processing of the large data sets. imMens alters the processing of large data sets through the use of data tiles, where each tile is representative of a materialized view within the database. Additionally, imMens performs operations on the data tiles simultaneously, vastly improving the performance of the visualizer. A technical weak point of imMens is its inability to account for a user’s work environment. For instance, the paper mentions that imMens would be a better overall system if it could account for the hardware constraints of a user when creating data visualizations in order to generate visualizations that are optimal for the user’s specific needs. This is just one example of a weak point of imMens, and it is one area that can be improved going forward.

When prioritizing the performance of a query rather than accuracy of said query, it would be more applicable to utilize approximation rather than building data cubes. If an interface attempted to provide the query results to the user in “real time”, then utilizing approximations would be preferable. For instance, it would be appropriate to perform an approximation on a large lexicon containing word connotations in a natural language processing database, since performing an approximate query on a subset of the database would still yield an accurate result (yet less generalized). 

Data cubes are more applicable than approximations when working with large datasets where accuracy is the utmost priority when performing queries on the database. For instance, a database used to generate reports to influence policy should prioritize accuracy above all else. When performing queries on a large dataset (such as the database used to create these analyses), the goal is typically to retrieve a generalized inference in relation to the subject at hand. In this case, the use of data cubes would be preferable since they ensure a higher accuracy in comparison to the use of approximations.

## zl2891: Charlotte Li

Q1. For the BlinkDB paper OR the Immens paper
1. The technical contribution of the ImMens paper is that it utilizes multivariate data tiles for data reduction and allows real time interaction on visualization such as brushing with parallel processing.
2. ImMens shines with fast response time with interactions such as brushing and linking as well as preserving specific characteristics of data, such as outliers and less frequent patterns, while reducing sizes of large data. It also provides good solutions for varying granularity of data binning based on the visualization resolution, which seems intuitive to do given the end user goals. 
3. Some limitations of the ImMens system include not being able to support interaction at high dimensions, not being able to optimize specifications based on client-side information, and it is expensive to compute a lot of data tiles given high dimensional dataDescribe. These limitations are hard for interactions that require multi-dimensional computation and also constraint the system on performing well on really high dimensional data. 
4. One possible extension as mentioned in the paper is to consider combining approximations similar to that in the BlinkDB paper with the data tiles computation to afford better performance while computing data with high dimensionality. Another extension can also be to monitor end user information to provide more customizable bin sizes and dimensions. 

Q2. Now compare the two papers
1. I think interfaces that are meant for visualizing high dimensional data are more suited for approximation. An example of this can be imaging data. It works well with approximation because sampling will preserve the dimensionality and also allow better query processing. Approximation also works well with interfaces that are designed to create new types of visualizations/explorations because it does well with approximating novel, ad-hoc and complex queries. 
2. While data cubes might not do well on high dimensional data, I think data cubes will apply well to interface that have very granular changes in data, (such as stock?or other time-series data) which is hard to capture with sampling. It is also more suitable for a set of more predictable and repeated user behaviors (such as performing similar comparisons on different data), and can have limited expressiveness.  

## kg2949: Kevin Gao

For the BlinkDB paper OR the Immens paper

(Analyzing the ‘Immens’ paper)

* State the technical contributions.
* Describe its technical strong points: where does it shine?
* Describe its technical weak points -- when does it not help and why?
* How could this work be improved/extended?

Technical Contributions: 
Contributes a novel system for visualizing large-scale data that leverages binned aggregation techniques. 

Strong Points: 
The strong points of this paper include how it endeavors to show the improvements and benefits of the binning techniques over the main competitor: random sampling. I personally found the most persuasive argument to be the image of BriteKite user check-ins from binning vs BriteKite user check-ins through random sampling. It showed multiple relevant relationships in the data through aggregate binning that random sampling missed. 

Weak Points: 
I think the biggest weak point in Immens is that Immens is still inherently accessing all data. Its performance improvements are related to being able to effectively multi-thread the database queries by breaking the queried data into smaller data blocks. It gets around needing to access the full dataset by leveraging the ability to break/access adjacent bins when expanding. However, I wonder what would happen if someone were to try very hard to ‘break’ Immens, and say attempt to expand the view from one bin to ‘all bins’ in one action. That seems like it might cause some map-reduce type issues when all bins need to be aggregated.  

How could this work be improved/extended: 
In extending this work, I would possibly like to see what one could do to when one wants to work with both wide and dense data (that is, data that is too wide for a dense data cube to adequately represent, but at the same time one wants to work at a granularity where a sparse data cube that omits information would would be unacceptable). Would there be an adequate solution for this situation, or is this a matter of trade offs that one needs to inherently accept as part of the working process?

Now compare the two papers

* What interface characteristics make approximation more applicable 
  than building data cubes (immens)?  ​Construct an example  

I would say an example a dataset where approximation would be more applicable than data cubes would be in an extremely noisy dataset where we are less interested in ‘red herrings’ and non-dominant subliminal patterns in the data and instead want to condition ourselves only on the most significant patterns within the data. One example (vaguely related to a project I worked on in the past) was a situation where we had very noisy data and where there were many features and patterns which were often red herrings and did not offer a meaningful contribution to solving the task that we needed. Instead, a smaller sample of data might serve to heighten the more prevalent clusters and patterns in the data, and as long as the more prevalent patterns are much more frequently to occur than smaller patterns, then one might only want to operate on dominant patterns. (As a sort of parallel, consider an advertising campaign. It’s impossible to market to every small sub-market for a large product, so advertisers will create an advert that appeals to broad patterns and hope that they can capture a larger set of the populace than caring about the smaller, less apparent patterns). 

* What interface characteristics make data cubes more applicable 
  than building approximation?  ​Construct an example 
An interface that would make data cubes more applicable than an approximation would be a dataset where there are many subliminal patterns that exist within the data, but might not be captured by normal random sampling techniques. The most clear example would be the BrightKite user check-in data set used as the motivating example for Immens. In this data set, a sampling technique turned out to be inadequate to capture all patterns and relationships that existed within the data, as one could clearly see certain patterns (such as cruise-ship routes and US highways) outlined in the binned analysis of the BrightKite data, but where ignored in the sampled output. If such patterns exist within data and we were to be interested in this data, then a data cube approach would be preferable to a sampling approach. 


## cab2299: Ciaran Beckford

The imMens system attempts to address the issue of scale in data virtualization, particularly that of real-time visualization. Most extant visualization systems fail to recognize this issue and as such the system performance suffers immeasurably. imMens contributes a visualization system that uses multivariate data tiles, WebGL’s parallel computing and GPU access power, and binned aggregation. The system averages 50fps in all of the scenarios tested and is “invariant” to the size of the original dataset. 

The imMens system shines with its data reduction using binned aggregation and data cubes. Instead of a single data cube like in Profiler, it employs the use of multidimensional data cubes which allow the system to reduce the number of records from an original 312.5 million records to only half a million records. In the evaluation of the system, the authors pitted imMens against Profiler and Profiler could not handle more than 10 million original records. 
 
The imMens system inherently limits the number of dimensions that can be visualized. It only uses three and four dimensional data cubes as five dimensions becomes too computationally expensive. The paper gives the example of a user wanting to “explore the geographic distribution of checkins across 24 hours in a particular day” and unfortunately this would require a five dimensional data tile. 

The data packing was an interesting choice for me. The system packs the data into an image format that allows WebGL to take advantage of said format and utilize parallel processing. The authors acknowledge that a different data packing scheme might be more efficient and leave that up for future research. 

When the interface needs to show many data points (such as in heatmaps) without degrading the performance of the visualization, building data cubes is more applicable. The imMens paper gives the example of the BrightKite user check-ins: the sampled data does show clusters of checkins overlaying the map of the United States but misses out on the intricate details of the dense visualization by imMens. The imMens system has so many data points that the user checkins capture the US highway network and major cities. When the interface doesn’t require more complex or multidimensional visualizations but is still faced with the similar problem of visualizing large amounts of data, it is better to use approximation and sampling. If you want to visualize the average number of tweets by certain age groups, it may not be necessary to aggregate the trillions of tweets when a sample can do the same thing plus or minus a fraction of accuracy. 


## hz2653: Hazel Zhu

For the Immens paper:

* State the technical contributions.
The technical contributions of the imMens paper are two-fold in addressing interactive scalability. Firstly, it introduces precomputation of multivariate data tiles that decomposes data cubes into 3- or 4-dimensional projections for flexible data management. Secondly, it introduces parallelize data processing that uses a dense indexing scheme to simplify parallel query processing. 

* Describe its technical strong points: where does it shine?

It is able to allow real-time brushing of data of more than 1 billion records with a sustained performance of 50 fps. According to the paper, imMens is the first system that allows real-time brushing of data of this size. Aside from the results, the integrated methods of multivariate data tiles and parallel processing eliminate reduces the size of data stored and eliminate redundant computations. 

* Describe its technical weak points -- when does it not help and why?

imMens cannot deal with compound brushing of high dimensional data. Currently, data tiles in imMens are reduced to 3- or 4-dimensional cubes. However, brushing of data that is more than 4 dimensions would require computation of 5-dimensional data tiles, resulting in a large increase in the size of tile. 

* How could this work be improved/extended?

As the paper points out in the section for future work, one possible extension for this work is to provide an interface of visualization construction, such as the drag-and-drop interface in Tableau. This would greatly enhance the non-technical users’ experience in interacting with the system and broaden the target user groups to include those who are not familiar with coding visualization specifications.


Now compare the two papers:

* What interface characteristics make approximation more applicable than building data cubes (immens)?  ​Construct an example.

I think approximation is more applicable than building data cubes in the exploratory stage of data visualization, or if the purpose of query does not require a very high level of accuracy. This is because currently data cubes cannot support compound operations on high-dimensional data, yet at the exploratory stage of visualization, when the data analysts are unsure about the relationship among different dimensions of data, it is more convenient to sacrifice some accuracy for fast queries that preserve the dimensionality of data. Scenarios that do not require high accuracy but rather scalability and speed, such as ads update, would also make approximation more applicable because in such cases approximation with sampling would greatly reduce both space cost and computational cost yet still offer a reasonable result. 

* What interface characteristics make data cubes more applicable than building approximation?  ​Construct an example.

Data cubes are more applicable for visualizations of lower dimensionality but requires higher accuracy, and focus more on producing informative, accurate and interactive visualizations rather than generalizing trends for large data. An example would be time-series data that allows users to select data at a specific time. Approximation with sampling would not be able to represent such data accurately. 

## cc4651 Chuhui Chen 
imMens implements Binned Aggregation which groups data points into different categories to maintain the efficiency. The strength that distinguishes this model with similar models such as Profiler is the implementation of parallel query processing which increases FPS during brushing and linking especially for large datasets. One of the weaknesses as Authors mentioned in the paper is limitation on the dimension of data tile. Also, How reliable are those predefined categories in Binned Aggregation? For temporal data, it makes sense since there are limited options like day, hour, minutes. But for random numerical data, where do we cut the boundary for each interval and what is the reason? One possibility to solve the data tile dimension problem is to allow users to operate on a small scale of data. For example, instead of a whole U.S heat map shown in Figure 4 in the paper, we can display a small region only.

Data cubes are no good for non-expert. As users have to define key measurements for the data cube. This means the interface user should be professional rather than a user who just wants to explore the data set. And another key aspect is the intractability. If the user can interact with the plot, such as hovering a point on a line, a data cube is very useful since we can retrieve the information related to the data point from it. If the final graph is for demonstration purposes only, approximation is good enough.

## sl4922: Su Li

1. Liu et al proposed binned aggregation as a new way to address the scalability issue. In addition, to address the latency when interacting with large dataset,  Liu et al integrated multivariate data tile(projection of data cubes) and parallel processing (because aggregation queries can be executed separately using integer index of the bin). They also implemented using WebGL so the visualization can utilize GPU processing. 
  
  Immens address the problem of big dataset through binning instead of data reduction. Common data reduction methods like sampling, filtering may result in missing outliners or not being representative. Binning aggregates data but also preserves the pattern and outliners. In the meantime, since the bin size/interval is not determined by the size of original data, it's not limited by scale.

  Binned aggregation chart in Immens only supports 2 dimensions - bin and color. Additional dimensions have to be trellis plots. Therefore, it does not help if there are more than 2 dimensions to analyze.

  Liu et al mentions that the precomputing all possible data tiles on server can be expensive and thus graceful degradation is important before data tiles are done computing. They proposed possibly using approximate tiles based on sample. Sampling can still take time and is useless computation once the data tiles are ready. Therefore, maybe this work are explore some computation & visualization techniques to compute data tile in an order such that they can use a few tiles to blurry-represent an area/part of the chart.


2. Approximation is more suitable for visualizing numeric/continuous data on line charts since data cube is essentially transforming numeric data into categorical data. Approximation can still generate a line similar to the full population, while data cube would need very small bin (expensive) to achieve that. For example, if the task is to visualize weather/temperature change of every hour in the past 7 days, approximation will generate a streamline while data cube might generate lines abruptly going up/down. It would be hard for the viewer to see how the weather change over time.
Data cubes are is more applicable for geometric data (and the following brushing interaction) than building approximation. For example, using data cube to visualize Covid vaccine distribution. The cube can be built from county level and aggregated initially showing state level and as the brushing happed, the calculation can be done quickly by using the pre-built data cubes. 

## awy2108: Alex Yao

Immens paper:

The two main technical contributions of this paper are 1) a formulation of visualization mappings for binned aggregations, and 2) multivariate data tile representation of binned values. 

Strengths:
* Meshes theory and practical implementation very well. The paper describes theoretical design decisions, but backs it up with concrete implementation considerations such as the data tile storage format which make the overall design convincing.
* Data tiles and computations are designed with parallelism in mind. This paper takes advantage of the growing prevalence of parallel GPU rendering to optimize performance, making the design future looking.

Weaknesses:
* The measurements section does not seem to clock the data tile construction time, only the client side visualization time. While the point of the paper is mostly the brushing + interactivity, it would have been nice to see the precomputation metrics.
* No user parameters mean the technique might not generalize to all computers. There is no sense of a user requesting certain degrees of performance, so the parameters appear to only be optimized for one use case.

This work provides a convincing argument for data tiles as a mechanism for enabling fast binning based visualization interactions. It describes sets of common 1d and 2d binned plots spanning various applications. A possible extension of the work is adding a performance constraint option to the algorithm. This would decide the scale of the tiles based on the user preference for certain response times vs. local cache sizes.

Paper Comparison:
* Approximation is more applicable than data cubes for general database side queries where latency is important. The underlying approximation computation engine is still a database evaluation engine. The use case is defined as taking in general sets of queries and quickly evaluating results using sampling techniques. However, it does not cache or handle intermediates for sequences of queries. Adjusting one parameter would require re execution within the context, regardless of how similar.
* Data cubes are more applicable for binning based aggregations rendered on a thin client. The point of data cubes is to enable fast interaction over certain views, as generating the entire cube is both computationally and space intensive. The precomputation benefits interactive applications by minimizing the total computation required during fast user interactions. However, AQP techniques can be used to quickly produce the bin values within the data cube, so the two techniques are not exactly disjoint. This could further speed up server response times to the client.

## jat2164: Jeff Tao 

**Technical contributions**

BlinkDB contributes a novel approximate query processing engine based on stratified samples that can respond to queries that are declared with latency or maximum error constraints. It can process a broader range of queries than prior systems, specifically any query with a predictable (based on the query history) set of columns used in grouping or filtering. To this end, it contributes a method for building and selecting multi-dimensional (grouped by more than one column) samples against the set of known (predictable) query columns, taking into account query column set likelihood and sample storage cost.

**Technical strong points**

BlinkDB is able to efficiently build a set of stratified samples, accounting for query likelihood and storage cost, and is able to select from between these samples at runtime, even when no existing sample covers all of the columns in a query. The application requesting the query is able to specify a latency or error bound, which seems to allow interactive applications to make use of this system in a variety of situations by optimizing for latency in certain interactive use cases where immediate feedback is important or for error when latency is less of a priority.

**Technical weak points**

Sample creation takes a significant amount of time (5-30 minutes), and samples must be re-computed if statistical properties of the underlying data set change. The time to generate samples and infrequent re-computation raises the question of what the possible use case for this system is. It doesn't seem like we would use BlinkDB for analytical workloads in which new data is always incoming. If we're willing to invest that much time in computation of stratified samples, are there more direct types of pre-computation that are more worthwhile and that might return more precise results?

I'm also curious about the statistical bias introduced by overrepresenting groups with small cardinality. The authors describe a scheme in which the relative sample rate for each group is tracked and then results are weighted accordingly. This simple technique works for straightforward aggregation functions. Can it be applied to all types of aggregation?

**Comparing the papers**

BlinkDB's approximation for predictable column query sets allows it to fulfill a wider range of potential queries. As the BlinkDB authors note, many analytical workloads tend to group/filter on a small, well-known set of columns, so the predictable query column set assumption holds up and allows for fulfillment of otherwise arbitrary queries. BlinkDB seems like an appropriate choice for application domains where certain group-by characteristics are important (e.g. geographic regions) but the interface provides open-ended querying configurations for the user to specify.

Data cubes allow for quick retrieval of pre-computed aggregations over multiple dimensions. An ideal use case for a data cube is for a highly interactive visualization, in which the user brushes and zooms over a visualization and low latency is a priority.