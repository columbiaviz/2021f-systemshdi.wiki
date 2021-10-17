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
 Approximate Query Processing and Materialized Views are most impactful in my opinion. Those optimization techniques greatly reduce computation time.Materialized Views increase the reusability of past results.Approximate Query Processing reduces data required by taking samples from the original data and aim to provide fast and approximately correct result which reflects the trend. When I did assignment 1 using Tableau, I suffered a lot during the test due the size of the data. Dragging an attribute accidentally would freeze my computer for a couple seconds. When undoing such a mistake, materialized views seem handy. We don’t need to plot every single data point to analyze a correlation for such a large dataset. As long as our samples can reflect such a relationship to a similar degree, our analysis is sound.

The questions they try to answer are totally different. How to use past results ? - Materialized Views. How much data do we need to generate a satisfying result? - Approximate Query Processing. Can we predict future requests or the priority of requests? -User Modeling & Query Prediction. When multiple queries are executing together, can we schedule the source or work to minimize or speed up the repeat computation? - Multi-Query Optimization (MQO) & Shared Work. What is the fast data structure for data lookup?Indexing Techniques

We need to know the type of the data it takes, the  operations supported by the interface, and users’ intent. For example, when users use the interface for analytical purposes on multi dimensional data,  Multi-Query Optimization, Materialized Views, and Approximate Query Processing becomes the key. 
