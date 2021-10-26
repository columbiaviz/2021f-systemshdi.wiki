### Instructions


```
## YOUR UNI: YOUR NAME

For the autoadmin paper:

1. Summarize the key technique.  Describe the inputs, the outputs, and 
   the key algorithmic ideas.
2. What is its relevance to human data interfaces?   Can it be directly adopted?
3. Speculate why Autoadmin doesn't support all of the different types of optimizations
   that we have read about over the past weeks.

For the PVD paper.

1. Summarize the technical contributions.
   (what is main information/representation/technique that it builds on?)
2. Since it is a short paper, it lacks many details.  Speculate on its relationship
   with Autoadmin.
```


# Reviews

## awy2108: Alex Yao

AutoAdmin

1. This paper presents many different principles and designs explored under the long running AutoAdmin research project, all motivated under the goal of producing a self tuning DBMS. The catchy phrase summarizing their approach is “monitor-diagnose-tune.”
The first major technique is in physical design tuning. The paper demonstrates a mostly automatic tool created by the research team for database tuning. As input, the user provides the databases, expected workload, and desired constraints to the tool. The tool also has direct access to the SQL server query optimizer, which can compute speculated results (i.e. given a hypothetical physical design, what would the optimizer return). The tool returns a design spec, which can be applied and iterated over again. It seems to me the key algorithmic ideas in this work are related to search space pruning. One could imagine a brute force approach would return an optimal design, but this is infeasible under complex sets of queries and constraints. As such, the authors prune table groups and column groups early with only a few final enumerations.
The second key technique is an exploration of the difficulty and design of monitoring techniques. Although less relevant to vis, the authors identify key metrics such as the GetNext() count in pull based execution which efficiently provide insights on query progress. Their proposed system SQLCM augments a user-in-the-loop DB tuning workflow by allowing a user to specify metrics and use them during tuning.
2. The authors directly address a visualization example for auto-tuning histograms. The relevance is that HDIs need to query databases efficiently for data, and the underlying physical design could be tuned for higher HDI performance. An experienced AutoAdmin user could likely use the tools to optimize for an HDI, implementing custom monitoring metrics and then providing a good spec to AutoAdmin for tuning. However, it is likely that an extra component could be inserted in the loop which specifies the workload and constraints in terms of the HDI layout.
3. AutoAdmin already optimizes for performance under a limited set of optimizations. Adding extra optimizations like those discussed recently could blow up the search space. Also, this is an older paper, and at the time of writing SQL Server may not have any idea about the columnar optimizations presented in more recent papers.

PVD

1. PVD is a tool intended for visualization designers to optimize the physical architecture in their visualizations. The system removes the need for an experienced DBA to optimize their queries. The interface allows a designer to construct visual elements, receive recommendations for architecture designs, and simply apply them. 
2. The relationship to AutoAdmin seems to be an extra layer for determining the expected workload and desired constraints. In this case, the primary criteria a user cares about is latency. The scope is limited to specifically optimize for fast response times on queries rather than broader user defined criteria. Additionally, the expected workload is implicitly specified by the type of visualization chosen. It also needs to address new challenges since the space of optimizations is much larger, and the product is not tied to a specific DBMS space like SQL server.

## zl2891: Charlotte Li
For the autoadmin paper:

Q1.The key technique of the AutoAdmin paper focuses on automatically organizing the physical design of databases based on query workload, and infrastructure monitoring so that the database performs well on tasks over time despite changes in the database. The input of this auto-tuning system would be to query workload and execution feedback from the database and the output of this system would be physical design of databases (if anything needs to be changed to accommodate for changing input). The key algorithmic idea for the paper is to continuously monitor how the database is being used and how well it is behaving and automatically optimize the physical design of the database if the performance surpasses some threshold. \n
Q2. This is relevant to human data interfaces in that the physical design auto-updates partly relies on the type of task a user consistently performs with the database. Thus understanding user behavior and translating such behaviors and goals into database query language let us adopt the automatic tuning targeted for specific tasks and make achieving the task easier and better. \n
Q3. I think there are several reasons why AutoAdmin might not support all of the different types of optimizations we have discussed over the past weeks\n
1. Some optimizations such as data cubes don’t scale very well to larger high dimensional data inputs, and for AutoAdmin to generalize to most database systems it is hard to incorporate optimizations that only apply to some databases. 
2. Some optimizations incorporate some uncertainty and error along with the optimization and such uncertainty might be hard to evaluate in comparison to other optimizations for the auto-tuning process.
3. Trying to incorporate all possible optimizations might drag down the performance of the auto-tuning system specifically with the tuning component in testing and comparing different optimization options.

For the PVD paper:

Q1. The Physical Visualization Design paper builds on the idea of abstraction of interactive visualization and different techniques for physical data optimization, and provides a pipeline that facilitates the back and forth of visual interaction design and physical data organization that supports certain visual interaction design. 
Q2. The PVD paper expands the idea of automatic tuning in the AutoAdmin paper and adopts the idea of optimization of physical data based on query workload in automatic tuning and combines it with the visual interaction design workload to produce a system that is used for visual interaction design that is aware of the backend database setup.
