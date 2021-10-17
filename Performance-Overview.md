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


