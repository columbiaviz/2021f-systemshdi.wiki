### Instructions

Over the next several weeks, you will practice writing paper reviews similar to
reviews written for research paper submissions.  [The readings list page](https://columbiaviz.github.io/2021f_w6998/papers) 
links to some "how to review" papers.   If in doubt, compare with alternatives/related work.

This review will be for the required **Instrumental Interaction** paper.

Use the following template and add your review at the bottom of the page.

```
## YOUR UNI: YOUR NAME

Choose the top 2 database techniques that are most impactful for building human data interfaces.
For each, specify the metric for "impactfulness", and describe their impact using an example.

The paper surveys a large number of optimization techniques and how they function.   Do they all
optimize the same parts of an interface, or do they each tackle different settings?  Elaborate.

For a given interface, what information would be needed to choose the appropriate optimization
techniques to apply?   

```


# Reviews

## cc4651 Chuhui Chen
 Approximate Query Processing and Materialized Views are most impactful in my opinion. Those optimization techniques greatly reduce computation time.Materialized Views increase the re-usability of past results.Approximate Query Processing reduces data required by taking samples from the original data and aim to provide fast and approximately correct result which reflects the trend. When I did assignment 1 using Tableau, I suffered a lot during the test due the size of the data. Dragging an attribute accidentally would freeze my computer for a couple seconds. When undoing such a mistake, materialized views seem handy. We don’t need to plot every single data point to analyze a correlation for such a large data set. As long as our samples can reflect such a relationship to a similar degree, our analysis is sound.

The questions they try to answer are totally different. How to use past results ? - Materialized Views. How much data do we need to generate a satisfying result? - Approximate Query Processing. Can we predict future requests or the priority of requests? -User Modeling & Query Prediction. When multiple queries are executing together, can we schedule the source or work to minimize or speed up the repeat computation? - Multi-Query Optimization and Shared Work. What is the fast data structure for data lookup?Indexing Techniques

We need to know the data it takes, the  operations supported by the interface, and users’ intent. For example, when most users use the interface for analytical purposes on a small data set, Materialized Views becomes the key and Approximate Query Processing becomes irrelevant.

## hp2565 Haoran Pu

 - Q1: There are a few that stands on all of my criteria (Generalizability, Interpretability, Proofability):
    - AQP: The idea is to perform a data reduction on large data to approximate the measure so that 1) the reduced data is small enough for linear complexity computation and 2) the approximated result has a high probability to contain in a small interval around the true value. Most of those techniques are interpretable, provable (mostly required a probability proof where the assumption is mostly fewer than any real-life situation, based on the proof we can know why it works), and generic (the assumption is small enough that supports in most cases). 
    - Materialized Views: this one is the technique of caching datasets for similar queries (such as queries with a filter variable) so that the computation can be reduced by just a look-up. Just from a quick glance, it is generalizable to a specific database structure (based on specific query command such as a filter) as well as interpretability (it's quite obvious that querying operation in a look-up view is much faster than querying the entire database repeatedly). However, given the uncertain size of the cached view, I do taste a sense that generalizability, interpretability, and profitability are less obvious than AQP.

- Q2: I would say no. Some are from a database execution perspective such as AQP, Materialized View, Multiquery Process Optimization where user interaction is independent and can be implemented as a database standalone feature, and the others focus on the optimization where user actions are involved. (Query prediction, lineage) In such a case, the design will change significantly based on the type of visualization. (And from an implementation perspective, such things needs a middle-tier backend to make the decision since the database will not code those features with such low generalizability)

- Q3: A few measures from my mind (from the most abstract to the most resemble as a user interaction):
   - What is the formula? E.g. If it is a well-established on such as sum/average sum, we can then apply AQP based on Hoeffding bound.
   - What is the query structure? If we know there is a filter, we can apply materialized view or if there is a Join, we can apply a join-based AQP.
   - What is the visualization execution plan? This will involve the user intention which can be used for query prediction and lineage.



## by2297: Ben Yang

For User Modeling/Query Prediction, we know that there is a lot of potential for exploring things in the recommendation space for streamlining what the user needs queried and when. There is also a lot of existing literature in other computer science subfields that can streamline this process. The metric for impactfulness for this technique would be the amount of time decreased in the exploratory part of data visualization - quicker userflow leads to more time to do other important tasks. Data analysis can be shifted from a less exploratory nature to solely analyzing key insights and gathering important data for future tasks. In my opinion, solving User Modeling/Query Prediction would remove a lot of the headache surrounding data analysis and streamline a lot of data visualization platforms. 

In a similar veing, Approximate Query Processing would also help with tackling the exploratory part of data analysis. If we can draw a randomized sample that is extremely representative of the entire population, we can spend less time and resources generating those visualizations and spend more time iterating on solutions drawn from those data analyses. The main metric for impactfulness in this technique is error in addition to time. This technique primarily cares about how fast we move on from exploratory tasks to getting good insights. However, since there is now inherent error in our exploratory process, we must also be able to measure with our insights are just plain out wrong due to missing a few chunks of data. The motivating example here is the fact that a lot of companies have masssive amounts of data, and previous algorithms won't cut it for petabytes of data.

Most of the optimization techniques discussed in the paper are focused on different types of query optimization on both the user and database end. Materialized views, for example, it focused on database optimization and making it so that the same calls don't have to be performed again and again on the database. Past queries are kept if they overlap with current and future queries. AQP is all about figuring out whether all the data needs to be queried or not for the task. User Modeling & Query Prediction is about recommending good queries, while MQO is about running multiple queries in parallel for performance benefits. Lineage/Provenance techniques are about storing metadata to provide more insights about analyzing one's own queries to make future queries more tight, and indexing techniques are database struturing techniques to make queries pre-computed and faster from a performance standpoint. All of these six topics are related to how performance increases for queries.

One would need information about the size and general shape of the dataset. Furthermore, one would need to know how much space one has for their own algorithm. For example, to conduct AQP or Indexing techniques, it is important to know how large the data is and whether it is good enough to only randomly sample 50% or 75% of the data. Shape of the data is important for indexing techniques. The other methods all require storing some sort of metadata or ML model , which requiring their own training and resources to implement properly. If these resources are unavailable, the technique cannot be implemented.

## kg2949: Kevin Gao

Choose the top 2 database techniques that are most impactful for building human data interfaces.
For each, specify the metric for "impactfulness", and describe their impact using an example.

Materialized Views: 

Materialized Views appear to be the current state of the art database technique. Materialized Views are impactful because they allow queried data to be re-used, which reduces overhead for redoing queries especially across large datasets. Additionally, the extension of materialized views into data cubes that process both the requested query and loads in some related/associated data as part of the query results in drastically reduced runtime for most run-of-the-mill operations. To demonstrate the utility of Materialized Views, one can consider a user who wants to run two queries (in this case, let’s say a mean and median of a field) in some table A. A naive system would run two full sized queries in table A, checking each row twice to compute the mean and median, requiring two database queries, which may be expensive on large-scale operations. On the other hand, with the pre-loading of the materialized view methodology and application of data cubes, the second query is ‘cached’ so to speak and the second operation to run the mean after the median can be run on a smaller, precomputed data cube and thus save time. It’s also possible, depending on the definition of the data cube, that the median was pre-computed along with the mean and thus the second query could be a O(1) lookup operation instead of a full scale or abridged query. 

Multi-Query Optimization

Multi-Query optimization is a technique that reduces runtime by leveraging multi-threading when multiple queries are submitted that share intermediate programming states. This saves runtime since instead of running the same subquery multiple times, the system can better leverage its multithreading resources instead of wasting resources recomputing the same values. An example of the saved runtime might be when an individual runs a more complex query across the same values in a table, and wants to look at results that are derived from processes that contain multiple shared stages. As a naive example, consider our example above with the mean/median queries. Assuming the individual is running a constrained SELECT statement that is the same for both queries, the system could run the SELECT statement once for both queries (instead of once per query), saving a potentially expensive full-database call. 

The paper surveys a large number of optimization techniques and how they function.   Do they all
optimize the same parts of an interface, or do they each tackle different settings?  Elaborate.

Each technique has the same overarching goal of optimizing the runtime of large-scale data aggregation operations. However, each technique is optimized to improve performance in different situations and operations. The paper notes that they sort the types of operations and applications of optimization according to Munzer’s typology, and notably each technique offers optimizations for different settings. As an example, we can consider the optimization made between Materialized Views and Multi-Query optimization. Materialized Views alone will not optimize speed during the first query (since it needs to execute at first), whereas MQO may potentially save time during the first query by aggregating shared intermediate steps. However, a pure MQO system will potentially lose out runtime on repeated similar queries (since it natively does not cache query results), whereas a MV system will make up space on multiple related queries as some operations can become lookups or are run on a pre-computed query result. On the other hand, MQO might save memory as it doesn’t require additional database storage for query results, whereas MV still requires the space to store the new computed table. 

For a given interface, what information would be needed to choose the appropriate optimization
techniques to apply?  

Based on each interface, in order to apply the appropriate optimization techniques one would need to conduct a study as to the user’s intentions, goals and unique dataset when recommending the proper optimization technique. We would want to look at the users intent (according to Munzer et al), as well as the projected query plan and task. For example, knowing the query plan would allow the system to decide whether to recommend ‘deep’ optimization such as MV or indexing (in situations where the user wants to drill deeply into one dataset or subset). On the other hand, if they want to do exploratory data analysis then a ‘wide’ plan might be more effective, in which the system can pre-compute related queries (with for example, query prediction, multi-query optimization and approximate query processing). If the user wants exact results (and is sensitive to specific outliers), then AQP should not be suggested, however if the user is only interested in summary data or wants to ignore outliers anyways, then AQP could be very viable. In short, knowing the user’s task and intent would help greatly in suggesting optimization techniques. 

## sc4917 : Samuel Coburn
When reading the paper, the two database optimization techniques that stood out to me were materialized views and user modeling and query prediction. Materialized views store the results of queries within the DBMS to generate faster query results for future repeated instances of the query. Materialized views directly impact the performance of retrieving query results as frequent query results are stored in their own tables for future use. One example in which materialized views are useful would be in a DNS server database. Frequently viewed domain names, like www.google.com or www.amazon.com, would have their results optimized in comparison to smaller websites with less traffic. User modeling and query prediction can be used to predict a user’s future query requests in relation to their previous queries on a database. Query prediction is impactful in its ability to predetermine a user’s requests and efficiently retrieve the results of future queries as a result. One example in which query prediction could be useful is a user querying a connotation lexicon for natural language processing. If the user queries both positive and neutral words from the lexicon, the query predictor can assume that the user will eventually query the negative words from the same lexicon. 

The optimization techniques described in the paper tackle different settings within a database. While all of the techniques are focused on optimizing the process of querying a database, each individual technique focuses on specific stages within the querying process. For instance, user modeling and query prediction uses the results of prior queries in order to determine future possible queries from a user, while multi-query optimization is centered around the actual processing of queries themselves. While both techniques end up optimizing the results of queries, both techniques are looking at the problem from different sides of the querying process.

 The most important piece of information needed in order to determine the appropriate optimization technique would be knowledge on the use of the database itself. In order to pick the right optimization technique, the developers would need to be knowledgeable on the types of expected queries on the database and the content within the database itself. For instance, a DNS database holds the IP address of public domain names. Knowing that this database is not too complex but many users will be querying from it at the same time, the most helpful optimization technique would likely be the multi-query processing technique. 

## cee2130: Carlos Eguiluz Rosas
In no particular order, these are the top two database techniques I've found to be impactful.

- DB Technique #1: Materialized Views
  - Metric: computation speed on diverse dataset sizes (alternatively estimated computation savings), decompression ratio (i.e. new size / old size), and system latency
  - Impact: My goal is to assure my audience that the interactions my visualization affords are fast and seamless. If my visualizations depend on (aggregate) data from several relatively large tables, then I would like for my queries to be executed quickly so that my visualizations are rendered in a short time. Because I expect them to interact with the visualizations several times, I would want my queries to be re-run/outputted in less time (via caching or pre-computation for example) so my audience isn't impacted by the additional re-computation. Finally, if I'm expected to send a lot of data from the DBMS to the front-end for rendering (say a scatterplot with 5000 points and unique encodings), then I would like for the pipeline to not be bottlenecked. Therefore I would desire for such data to be compressed to lessen the pipeline load and maintain low latency.
- DB Technique #2: User Modeling and Query Prediction
  - Metric: Quality of predicted-queries, number of predicted-queries, likelihood that user each predicted-query, and system latency
  - Impact: My goal is to explore a new dataset so that I can inform my boss of particular insights. Because I have no prior knowledge of the dataset, I perform a standard routine of EDA queries (ex. render basic visualizations of fields, transform some field(s), render visualizations using two related fields). I start noticing some interesting relationships between several fields and I would like to hone in on them. Given the fact that there are many ways to explore these relationships, I need some effective and time-efficient ways to dive deeper into the data. Having a personalized recommendation system that not only predicts which queries I expect to execute given my previous set of queries but performs predictions that would lead to better insights is valuable to me as a data explorer.

From my understanding, several optimization techniques directly impact the same parts of an interface, but not all directly impact the same part of the interface. Regarding the former, user-modeling-and-query-prediction and multi-query-optimization techniques can work together to recommend visualizations by providing quickly rendered and effective visualizations dependent on multiple aggregate queries that the user would desire based on their query history. Regarding the latter, lineage/provenance techniques work with meta-data, which is typically hidden from an interface thus inaccessible by users. Using the recommendation example above, this particular technique would create meta-data that wouldn't immediately be used by the recommender. Its stored meta-data can be analyzed to create data structure(s) for performing certain queries used by the recommender for visualizing.

The most important information would, for the lack of better words, be "what does the user want/need to do"-information. From both my professional experience and the reading, the user should be the primary motivator behind the design of an interface. Therefore, the chosen technique(s) should be tied to the user's wants/needs to minimize their pain points when using an interface. There's no point in spending time optimizing something that users won't use or be impacted by.

## jat2164: Jeff Tao

**Top 2 impactful techniques**

In my opinion, the two most impactful techniques are materialized views and approximate query processing. I would define the "impactfulness" of a technique as its generality (how many situations does it apply to?) and performance gain (in situations where it applies, how much of a speedup does it provide?) relative to other optimization techniques. That materialized views and AQP are general is supported by the fact that they are by far the most-used techniques in Battle & Scheidegger's survey. From a system design perspective, they correspond to two general principles in optimizing systems: materialized views make operations in the system faster by precomputing/caching results; approximate query processing avoids doing work in the first place by reducing the input data size. For any given system looking to optimize its performance, the question is less likely *whether* to use them but rather *how* to apply them.

**Optimization techniques vs. Part of interface**

Though all of the techniques optimize queries, one interesting dimension on which to categorize them is *time*. Materialized Views and Indexing necessarily happen *before* any querying has occurred. Approximate Query Processing applies *at the time of a query*. Query Prediction, Multi-Query Optimization, and Lineage are all necessarily computed *after* a query in preparation for future queries. Interfaces, too, are defined by how they express and change state over time. Over the lifecycle of a user's session with an interface, different optimizations will apply at different times. If the user initially asks for an aggregation summarizing a huge dataset, pre-computation via materialized views/indexing and limiting the scope of computation via AQP will help return results faster. After the initial query, if the user changes a few parameters but keeps the query structure mostly the same, Prediction, MQO, and Lineage techniques may help return successive results even faster. However, if the user suddenly changes their direction of analysis, prediction and re-usage of results may fail, causing performance behavior as if the user were querying for the first time again.

**How to choose appropriate optimization techniques**

Using the methodology of Battle & Scheidegger's survey as a starting point, if we identify the "how" operations in the interface according to Brehmer & Munzner's typology, we can look at the appropriate rows in the literature summary table for precedent on how to apply a given technique. In general, however, our usage of optimization techniques will depend upon the specific situation. 

- What latency expectations does the user have for certain operations? If the user is expecting instant (imperceptible) feedback, we may consider doing large amounts of precomputation stored in materialized views that might otherwise be considered unacceptable.
- How are the data stored in the database? A heavily normalized dataset requiring many joins might be slower than necessary if the interface only allows the user to perform a small set of queries. On the other hand, if the interface is very general and allows the user to perform arbitrary queries, the normalization will provide flexibility in constructing queries.

## cab2299: Ciaran beckford

Indexing:
Database indexing utilizes pre-computed data to provide logarithmic lookup times. Indexes use a variety of data structures like data cubes, data tiles, r-trees, and bitmaps to enhance everything from increased processing speeds of temporal/spatial data to faster lookups. The metric for their impactfulness on visualization could be the latency of user interactions. When users interact with data, they will ideally choose an action that has been precomputed and its lookup speed will be quite fast. The paper mentions the Kyrix system which precomputes specific areas of the visualization that the user can zoom in on. 

  
Lineage/Provenance Techniques:
Lineage/Provenance techniques create a paper trail of the user queries and store the lineage of these queries in metadata files. They often contain system logs and user interaction logs. These files can be used to anticipate future user queries by analyzing their behaviors. The metric for their impactfulness could be computational speed increases as shown in SMOKE: Fine-grained Lineage at Interactive Speed. The interface system linked to the database system can use provenance techniques to decrease query times through optimization. 

They optimize different parts of the interface. Some techniques, such as in Battle et al.’s research, involve predicting and modeling where the user will pan and zoom which allows the system to pre-compute certain views. Others such as MQO target execution plans and impact visualizing multiple visualizations such as in recommendation systems. Using provenance optimizations, the system can potentially optimize for a specific user and their interactions with visualization. 

Knowing how a user is likely to use a visualization interface can influence choosing the right optimization technique. For example, if it’s likely that the user will want to zoom in on a particular region or mark of the data, pre-computing those visualizations can optimize the computational complexity of the task by reducing it to a lookup. If the user is likely to perform many similar operations on the visualization, then implementing an MQO strategy is probably optimal. Guiding or limiting the user to certain types of interactions with the visualization can help with choosing the most appropriate optimization technique which also boils down to knowing how a user will want to interact with the data. 


## yt2448: YY Teng
 
**Choose the top 2 database techniques that are most impactful for building human data interfaces.**
**For each, specify the metric for "impactfulness", and describe their impact using an example.**
 
Technique 1: User Modeling & Query Prediction

Metric for Impactfulness:  Display speed upon user interactions

A few techniques tackle the same metrics, but Battle et al.’s ForeCache uses user input prediction to prefetch data that could respond to a variety of users’ interaction at fast speed. In comparison, Materialized Views require prior user interaction to optimize the display speed, which limits the types of user interactions. 


Technique 2: Approximate Query Processing

Metric for Impactfulness: System computation load

Lowering computational load can process data analysis faster, therefore, return results faster. Pangloss, an example using Approximate Query Processing, takes a small sample of the large dataset each time and iteratively renders results over time. For each iteration, the computational load is very low, and the results (although in approximation) start to return only after one iteration is completed. In comparison, Multi-Query Optimization (MQO) & Shared Work is similar in that it consolidates same data or same instruction to off load the system computation, however, for large dataset, the offload efficiency seems lower than Approximate Query Processing in a given period of time. 
 

**The paper surveys a large number of optimization techniques and how they function.   Do they all**
**optimize the same parts of an interface, or do they each tackle different settings?  Elaborate.**
 
The techniques tackle different settings of the interface, specifically in terms of different layers from data to visualization. I’m using the user - instruction - system - interaction - user diagram we discussed in class to make the following analysis. 

The three techniques - Approximate Query Processing, Lineage / Provenance Techniques and Indexing Techniques tackle the layer closest to raw data / system. Approximate Query Processing optimizes data selection, which is the earliest layer of data accessing on the interface. Lineage/Provenance Techniques optimizes the structure of raw metadata. 

Materialized Views and User Modeling & Query Prediction are similar in that they both have the system take a step ahead of user instruction. Materialized Views optimizes visual storage and retrieval, which is to bridge the memory usage on the system side with visualization needs. User Modeling & Query Prediction optimizes system response to user input, which focuses on the interaction performance of the interface. 
Multi-Query Optimization (MQO) & Shared Work optimizes the instruction layer of the interface.

However, all of the techniques have something in common, like the authors point out, that is they all to a varying degree predict users' tasks, targeting specific types of user interactions or tasks. 
 
 
**For a given interface, what information would be needed to choose the appropriate optimization**
**techniques to apply?**
 
All three factors: Data Model, User Task and User Goal could influence the choice of optimization techniques. 

Data Model - whether is a super large dataset, or stream logs, or spatial / temporal data type.

User Task type (how) - whether is repetitive interaction for display (pan, zoom), or a series of interaction following an analysis pattern (select, filter, aggregate). 

User Goal type (why) - to visualize/display, to discover insights, to streamline trends, etc. 



## zl2891: Charlotte Li 

Q1.
1. I think data provenance is one of the important techniques for building useful human data interfaces, specifically in the sense of curating interactions and making recommendations based on user behavior. It can also be used to analyze system performances. A specific example that comes to mind is the Lux, where operations in data manipulation are taken into account when visualizing data, which sometimes create a better “hit” in generating visualizations. I imagine that if more data provenance is taken into account than what is considered in Lux, better understanding of user intent and characteristics can be produced and used for prediction and recommendation. 
2. Another database technique that I think is important is Approximate Query Processing given the metric of scalability of visualization systems because this allows for data sampling that doesn’t require a lot of front end compute power. An example where I think this can be useful is in web-based interaction visualizations or web-based applications such as Observable. While Observable right now puts restrictions on dataset sizes, large datasets can be explored with the method of AQP given that AQP samples accurately represent the data at large. 

Q2. I would argue that most of the optimization techniques that have been employed tackle a similar part of an interface, specifically updates in data in terms of aggregation, or filtering. While I imagine aggregate and filter to be immensely helpful for deriving insights from raw datasets, especially given large datasets, as the author of the paper stated that areas such as encode and interaction types are not as well covered by existing research on database optimization techniques. 

Q3. 
1. User: users backgrounds are important consideration for choosing optimization techniques because their experience level in visualization and in data structure will inform the iterations of interaction with the data and quantity of data accessed at once (mature users might already know what data attributes they want and might be able to make and read more complex visualizations)
2. Data type: data type is important for determining the optimization technique as well because some technique such as indexing applies much better for some data (spatial-temporal) than others. If an interface is being built for specific data types then some techniques should be preferred over others 
3. accuracy/time: these are also important considerations because some interfaces tolerates lagging loading time/lagging performance while it doesn’t accept errors in data (maybe medical/health related information?) Others might accept some errors while requiring quick iteration and loading time (maybe analyzing a large quantity of user data?) These concerns will also cause the choice of optimization techniques to be different. 

## sc4294: Shelly Cheng

Choose the top 2 database techniques that are most impactful for building human data interfaces.
For each, specify the metric for "impactfulness", and describe their impact using an example.

1. Materialized views: a view where DBMS stores it as (e.g.) a new table in the database.
* Impact: the more frequently a view is accessed, the greater performance benefits are provided
* Example: imMens, which pre-computed data cube-like structures in advance, before a user performs any interactions, enabling fast indexing into the data to identify which tuples are relevant to the current viewport and retrieval of the pre-aggregated results relevant to the viewport with low latency. 

2. Approximate query processing: using statistical samples, such as progressive algorithms, to compute the query result
* Impact: reduce the inherent errors from a small randomized sample of the data. In real life, basic sampling only goes so far and won't be effective at massive scales such as terabyte and petabyte scales. More sophisticated and statistically aware sampling strategies can help users to extend the current scale of visualization work. 
* Example: Pangloss: users can direct it to continue processing certain viz in the background and revisit an approximate result later for verification. 

The paper surveys a large number of optimization techniques and how they function.   Do they all
optimize the same parts of an interface, or do they each tackle different settings?  Elaborate.

All the techniques have the same overarching goal: improve the performance, but they focus on different aspects of the interface. Some of the techniques such as materialized views and AQL are what database systems can implement on their own, while other techniques are what users can implement

For a given interface, what information would be needed to choose the appropriate optimization
techniques to apply?   
