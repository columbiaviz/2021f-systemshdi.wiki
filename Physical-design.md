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

Q1.The key technique of the AutoAdmin paper focuses on automatically organizing the physical design of databases based on query workload, and infrastructure monitoring so that the database performs well on tasks over time despite changes in the database. The input of this auto-tuning system would be to query workload and execution feedback from the database and the output of this system would be physical design of databases (if anything needs to be changed to accommodate for changing input). The key algorithmic idea for the paper is to continuously monitor how the database is being used and how well it is behaving and automatically optimize the physical design of the database if the performance surpasses some threshold.\
Q2. This is relevant to human data interfaces in that the physical design auto-updates partly relies on the type of task a user consistently performs with the database. Thus understanding user behavior and translating such behaviors and goals into database query language let us adopt the automatic tuning targeted for specific tasks and make achieving the task easier and better. \
Q3. I think there are several reasons why AutoAdmin might not support all of the different types of optimizations we have discussed over the past weeks
1. Some optimizations such as data cubes don’t scale very well to larger high dimensional data inputs, and for AutoAdmin to generalize to most database systems it is hard to incorporate optimizations that only apply to some databases. 
2. Some optimizations incorporate some uncertainty and error along with the optimization and such uncertainty might be hard to evaluate in comparison to other optimizations for the auto-tuning process.
3. Trying to incorporate all possible optimizations might drag down the performance of the auto-tuning system specifically with the tuning component in testing and comparing different optimization options.

For the PVD paper:

Q1. The Physical Visualization Design paper builds on the idea of abstraction of interactive visualization and different techniques for physical data optimization, and provides a pipeline that facilitates the back and forth of visual interaction design and physical data organization that supports certain visual interaction design. \
Q2. The PVD paper expands the idea of automatic tuning in the AutoAdmin paper and adopts the idea of optimization of physical data based on query workload in automatic tuning and combines it with the visual interaction design workload to produce a system that is used for visual interaction design that is aware of the backend database setup.

## sc4917 : Samuel Coburn
Autoadmin:
The first paper for this class’s reading gave an overview of the Autoadmin research project, a research project conducted by the Microsoft corporation focused on granting the ability of self-tuning to database systems. A key technique of the research was the design of what is described as the “what-if” architecture. The “what-if” architecture allows for the database system to build database configurations using both real and hypothetical data, which also allows the database system to make optimizations on these configurations. The existence of such a system is dependent on the optimizer’s reliance on metadata within the database, allowing for such hypothetical structures to be built. Additionally, the researchers assigned weights to different types of statements within a set of SQL statements in order to implement the understanding of the workload of a database. Combining this with an optimizer which picks the correct design structures for queries, the researchers were able to turn their approach of physical design into a searching problem. 

The discoveries and design of the Autoadmin research project is meant to be applied to database management systems. As a result, human data interfaces can also benefit from learning from the Autoadmin research. As shown in the paper, the researchers propose a self-tuning histogram, which utilizes many of the concepts mentioned prior in the paper. Since the research is being applied to a specific concept (in this case, histograms), the Autoadmin approach can not be adopted directly, but it can be adapted.

As mentioned earlier in the review, the workload modeling is computed using a standard set of query operations. Because of this, Autoadmin cannot possibly support every optimization type, since it only has access to a small subset of all possible operations.

PVD:
The second paper focuses on a tool called PVD which allows visualization designers to work on both the interface of a visualization and its physical architecture in tandem. PVD accomplishes this by representing interfaces as groups of SQL statements which are then processed by the tool. 

Although the paper is limited in its description of the tool, PVD can intersect with Autoadmin in various ways. For instance, PVD utilizes “the specification of interface design, architectural optimization techniques, constraints of the available resources and expectations of interactivity and responsiveness” as input to the tool. All of these criteria for the input into PVD are mentioned in the Autoadmin paper (as well as this review) as fundamental aspects of Autoadmin research. PVD utilizes the concepts discovered in the Autoadmin paper and builds on them to create a functional tool which streamlines data visualization design.

## hp2565 Haoran Pu

- Q1: there are several techniques combined to achieve the common objective: automating the physical design challenges for relational database.
    - 1: Search for the optimization scope: this requires the input of typical workloads (a query structure). This techniques consists of scope selection (1: compress similar workload, 2: find possible close-optimal physical structures to at least one workload, 3: merge and reduce physical structure to fit constraints such as storage, and 4: enumerate and truncate exponential search space)
    - 2: Customize and tune physical design: in this case, the input is the relevant query pattern or data statistics (this can be changed date by date), the output is a physical design of data partition: partition the multidimensional histogram so that each bin has an even distribution inside while number of bins are not too much to break the system
    - 3: Database execution summary: this technique is required for deciding to kill resource intensive queries or provide an estimate for section 2 optimization. In this case the input the count of executed tasks for each operator and the count of all tasks, and the output is a metric of weighted mean for percentage progression.

- Q2: I believe this paper takes the abstraction of physical design tuning from the database administrator or data visualization designers: it is not necessary for them to know the algorithm in detail, as long as the database provides the essential estimate of the optimized physical structure and corresponding metadata such as estimated execution time, it leaves the possibility to build the optimization in other field (eg. data visualization) based on the summary.

- Q3: This technique takes query (query patterns/query structure summary) as the input. In such a case, it is quite clear that the missing information about user cognition (e.g. PFunk-H) means there will be almost impossible to provide an approximation conditioned on user cognition unless some modified version of autoadmin.

- Q4: Assuming an entire data visualization system is a three-tier system (client which gives visualization plan, database which provides the source data and database physical design optimization, and a middle-tier server to retrieve and cache data from the database and provide an optimized set of data for client visualization), this paper's contribution is to specify the middle-tier system which combines both client visualization plan (visualization + interaction), database optimization plan (such as autoadmin), and network specification (latency) to output an optimized server data physical design.

- Q5: As specified in Q4, I strongly believe this architecture strongly dependent on autoadmin, especially the cost estimation and query estimation for the input of server physical design optimization.


## hz2653: Hazel Zhu

For the autoadmin paper:

1. Summarize the key technique.  Describe the inputs, the outputs, and 
   the key algorithmic ideas.

The AutoAdmin research project has contributed to the area of automating physical design for relational databases, self-tuning histograms and monitoring infrastructure. For automating physical database design, users input databases, representative workload that is defined as a set of SQL DML statements, constraints such as storage, time and alignment, and get the output of physical design recommendations.  The system prunes the search space of physical design, compresses the workload, selects initial candidates for the compressed workload and choose the best candidate through merging, reducing and enumeration. For self-tuning histograms, the system takes the workload of the input query, outputs an execution plan, which is executed, monitored, and optimized for future similar queries. Instead of relying on single column histograms, AutoAdmin uses STGrid, STHoles and ISOMER that represents multi-dimensional structure, so that the cost for multiple selection conditions on different columns can be better estimated. For database infrastructure monitoring, AutoAdmin introduces SQLCM prototype that takes ECA rules as inputs that specify the monitoring tasks, and produces monitoring results for different queries. 

2. What is its relevance to human data interfaces?   Can it be directly adopted?

In order for a human data interface to achieve good performance and provide good user experience, it is crucial that the corresponding physical design allows efficient query execution. Such a system that helps to tune physical design would allow designers to realize their interface design without being hindered by the physical design.

3. Speculate why Autoadmin doesn't support all of the different types of optimizations
   that we have read about over the past weeks.

In order for a system to support different types of optimizations, the query needs to be valid for different optimizations, and optimization-specific cost models need to be employed to estimate the cost. AutoAdmin doesn’t support all of the different types of optimizations because it takes a standard yet limited set of queries and it can be costly to have different models and search for the best one when doing optimizations.  


For the PVD paper.

1. Summarize the technical contributions.
   (what is main information/representation/technique that it builds on?)

The paper introduces the PVD tool that recommends directly applicable physical design architecture to the user when user enters interface design specifications, optimization techniques, constraints and expectations. With PVD, users are able to build visualization interface while optimizing the system architecture without the need for a separate design process or special expertise in architectural design. 

2. Since it is a short paper, it lacks many details.  Speculate on its relationship with Autoadmin.

PVD seems to be an extension of AutoAdmin. Similar to AutoAdmin, it also models query workload and recommends architecture with it as one of the inputs, yet in the case of PVD it is the view that are being modeled as SQL queries which allows visualization interface design to be linked with architecture optimization. PVD also addresses one of the limitations of AutoAdmin by providing different and customizable optimizations.

## CC4651 Chuhui Chen
1.1 Autoadmin can be split into two components: database engine tuning advisor(DTA) and self- tuning histogram. DTA takes assigning Databases Workload Storage, Time, Alignment constraints as input and output a physical design recommendation through a pipeline involving Table Group and Column Group pruning, Workload compression,Candidate set generation,Merge and Reduce,Enumeration and a query optimizer. Self-tuning histogram takes a query as input and generates a query plan for execution. Then a histogram is generated for the final result and the cost is estimated for tuning automatically. 

1.2 data interfaces such as Tableau definitely benefit from a  good physical design since the data extract is through query. But I do not agree with direct adaptation of such a model. Column group pruning does not seem reasonable in human data interface because we always need at least two columns for plotting. We need to take this correlation into account.  The weight for input query is also hard to define as it is strongly related to the user.

1.3 The focuses are different. Autoadmin focuses on data representation rather than data analysis. The target is more general therefore certain techniques such as data cube, bin aggregation does not seem applicable to this Autoadmin.


2.1 It aims for both high expressiveness and high performance by recommending the best architectures to adopt corresponding to user's desire interactions. 

2.2 PVD’s architecture recommendation system is like data interface version of autoadmin's DTA. It takes a query workload and constraints, constructs the recommendations and outputs the best one through enumeration. 

## kg2949: Kevin Gao

For the autoadmin paper:

1. Summarize the key technique.  Describe the inputs, the outputs, and 
   the key algorithmic ideas.
2. What is its relevance to human data interfaces?   Can it be directly adopted?
3. Speculate why Autoadmin doesn't support all of the different types of optimizations
   that we have read about over the past weeks.

(Answer to 1) The main technique used in this paper is to build a ‘self tuning histogram’ in the database optimization engine. The input is the query workload, as well as the histograms built by the result stream as a result from the Histogram build/refine module. The outputs are a series of histograms that are used to optimize the future database queries. The key key algorithmic ideas that it has is to fix the former (incorrect) assumption that multivariate histograms had in that not all columns/fields are equally likely to be queried in a multivariate histogram. Thus, they establish a sort of feedback loop system to keep a self-tuning histogram to keep track of which columns/variables are queried most often in the dataset. 

(Answer to 2) One might argue that there are two ways that this is relevant to human data interfaces. The first is that the speed of a query in itself is a important feature and form of interaction with a data interface. If queries are consistently too slow to function or run, then one might make the argument that the interface itself is ‘ugly’ in that it’s unusable or unpleasing for the human to interact with. By increasing speed for the underlying query, one is ‘polishing the windows’ so to speak in prettying the interface. Additionally, the process of query optimization is in itself a form of interaction with a data interface, for DBA’s. Since they’re changing features or configurations in the database to yield faster performance, one can argue that performance as a metric is a interface itself, in the same way that a bar chart is a response metric to changes/queries for data. As for AutoAdmin, I feel that it could possibly be adopted for current use, but its optimization suggestions should remain optional unless the user ‘opts-in’ to accept the produced optimizations. This is because at the end of the day, there’s a good chance that the human DBA has a better understanding of the data or future uses of the database that might not be known to the automatic optimizer, and while it’s a handy tool, without possible recourse to external information and all possible use cases the end user still might know best.  Additionally, physical database tuning does have associated overhead, and depending on the unique use cases of the client (and occasionally significant overhead with large databases), the client should have final say over whether the database should be tuned or not. 

(Answer to 3) I think one reason why AutoAdmin doesn’t support all the optimizations that we’ve read so far is because of the wide variety of databases and database structures that might exist for any given dataset/database. To search across all possible optimizations would lead to a very large search space, which leads to very high technical overhead which might defeat the entire purpose of automated optimization (meant to piggyback on extant optimization processes to increase the speed of a query). 


For the PVD paper.

1. Summarize the technical contributions.
   (what is main information/representation/technique that it builds on?)
2. Since it is a short paper, it lacks many details.  Speculate on its relationship with Autoadmin.

(Answer to 1) PVD is a data visualization framework that is meant to offer an optimal midrange ‘mix’ of performance benefits between performance and expressiveness, and offer a system to support the codesign of a visualization interface and data architecture. It seems to build on extant SQL Query optimizations by forming each view as a SQL Query and building a graph off of possible SQL queries. Additionally, it generates possible query workloads and optimizations, before solving a linear equation to find the optimal model. 

(Answer to 2) It seems that both PVD and Autoadmin are ways to optimize the underlying database query for data access tasks (on one hand, PVD wants to optimize database performance for data visualization tasks, Autoadmin wants to optimize it for general database tasks). Both PVD and Autoadmin seem to use the linear optimization approach towards optimizing queries, with the primary difference being that Autoadmin implicitly learns the users intent by reading queries, whereas PVD has the user directly state the intent of their visualization/query. 

## sl4922: Su Li

1.1 Agrawal et al. forms the physical design problem as a search problem and analyzed its challenges(search space too big, balance/constraint between nodes, scale). To improve the search efficiency, Agrawal et al. proposed to use frequent item set, compress workload input, constrained selection to reduce the search space. The input include Metadata, workload, constraint and the output is the recommended physical design. (to ensure the recommendations are accurate, the search problem should be run frequently to ensure it matches with the workload - Agrawal et al. built a tool to monitor the query plans the optimizer generates.) 

1.2 In this case, the human this interface is interacting with is a DBA. While monitoring the workload, it iteratively make suggestions to the DBA. It's improving the physical design by monitoring the interactions users have made.

1.3 The optimization we read has a focus on the previous workload and many optimizations we read previously does not take that into consideration. In addition, some of the optimizations (late materialization) on the layer close to the Visualization user, which doesn't dominate how the database's physical design.

2.1 Lana et al. present a tool aim to support the visualization designers to design the visualization without neglecting the system architecture. The tool takes in a mixture of design(including interactivity and responsiveness), architectural optimization ideas and limitation of available resources, then output expected response time and recommended optimizations.


2.2 Both of them are making optimization recommendations based on query. (Autoadmin is based on workload and PVD is based on the queries the visualization/interaction make.) In PVD, interactions is being modeled differently from views(Audoadmin does not differentiate on this and view both of them as workload).

## cee2130: Carlos Eguiluz Rosas

1. AutoAdmin was a research project dedicated to the exploration of self-tuning database system technology, more specifically the capability of dynamically changing the database’s physical design based on a set of queries wherein each query would contribute to the system’s design optimization that balances execution and structure. The project aimed to reduce a developer’s ownership/maintenance responsibilities of the database(s) so that they can work on something else. The self-tuning system would take a query as input, process it, generate a hypothetical physical design that would be a potential candidate for a new design/configuration, merge the selected candidate if it meets some benchmarks (part of “what-if” architecture), and return an optimized physical design via “self-tuning” histograms. 

2. Because human data interfaces rely on databases to deliver seamless interact-able experiences to users, an optimized database design that’s not only scalable but also provides low-latent data to the frontend is crucial. To paraphrase a famous quote, there are many ways to design a database, however, there are some designs that are faster and scalable than others. Regarding its direct adaptability, I believe that the “optimized” design could be indirectly adopted, more specifically, AutoAdmin can be used as a tool to mock how the interface would utilize queries to support itself.  

3. To my understanding, AutoAdmin doesn’t support all types of optimizations because its only been reviewed on a limited set of optimizations related to relational databases. It has essentially been scoped to just cover this specific type of database and, because testing for every type of optimization would take a very long time, this functionality is not supported so they used a generalized set of them. 


PVD paper.

1. PVD (Physical Visualization Design) is a system contribution that allows visualization designers to co-design the interface and system architecture of scaleable and expressive visualizations via a togglable interface. Based on the interactions specifications and query workload, PVD recommends what data structures to create and where to place them. Based on the design specs, it appears PVD is built on top of a database physical design system that provides an optimized recommendation that balances workload and structure.

2. PVD might be built on top of an optimized physical design recommendation system similar to AutoAdmin but more advanced given the date of this paper’s publication. The authors/developers of this paper may have found a way to include more visualization types and processed historical query data for each visualization type to come up with a more polished system. 

## jat2164: Jeff Tao

**AutoAdmin**

1. The lifecycle of AutoAdmin is "monitor-diagnose-tune". The system tracks query performance statistics looking opportunities for performance optimization, proposes and evaluates relevant physical design features, and applies the most promising ones. The inputs to the system are metrics about what queries are executed and how long they take. The outputs are changes to the physical database design targeted at improving query performance. The main algorithmic contribution is a method for the enumeration and evaluation of potential physical design structures, and techniques to manage the computation complexity of the large space of possibilities.
2. AutoAdmin is a generic system that can potentially be used to optimize any RDBMS workflow, including human data interfaces. The paper references indexes and materialized views, two optimization strategies that Battle & Scheidegger identified as being very common in optimization for visualization use cases.
3. A key algorithmic challenge in AutoAdmin is how to manage the large search space of potential optimizations to apply, as well as the fact that different optimizations "interact" with one another, wherein one optimization may change the performance characteristics of another, requiring analysis of optimizations in combination with each other. Each new *type* of potential optimization could considerably increase the size of the search space, especially if these candidates have to be considered in combination with other types as well.

**Physical Visualization Design**

1. The authors of PVD contribute a language for specifying visualizations and interactions in relation to SQL queries. This specification, along with specification of resource constraints and latency expectations, enables the PVD system to search for a system design appropriate for the given constraints. PVD applies a library of known and user-provided optimization techniques (which include functions for when such optimizations are appropriate and what the estimated speedup is) to a provided query log and models the optimization of the system design as an integer linear programming problem.
2. PVD emphasizes co-design of the visualization interface and the architecture of the system. AutoAdmin is designed to optimize for an existing workload (given a query log) and incrementally tune the physical design over time as the workload changes. Whereas PVD seems to enumerate all combinations of optimization techniques and queries, AutoAdmin has to prune the search space to make the search problem computationally tractable while accounting for interaction between optimizations. I suspect that this is an indication that the search problem is also a computationally complex problem for PVD.

## by2297: Ben Yang

The AutoAdmin paper's contributions are split up into three different techniques: Physical Database Design Tuning, Self-Tuning Histograms, and Database Server Monitoring. Together, these three techniques contribute to the overall goal of a self-monitoring Database Management System. AutoAdmin made progress in the Physical Database Design Tuning space by presenting Index Tuning Wizard, which includes the "what-if" architecture, candidate seclection, merging and bottom-up enumeration. The Index Tuning Wizard provides good recommendations for indexes and materialized views. Later on, this idea was expanded to create the Database Engine Tuning Advisor, which just includes some more features. For Self-Tuning Histograms, AutoAdmin has several different approaches including STGrid, STHoles, and ISOMER, which are all techniques that try to partition the data domain into disjoint buckets, helping query performances. STHoles and ISOMER are just improvements on this idea. AutoAdmin's main contribution to Database Monitoring is SQLCM, which allows users to specify monitoring tasks in a declarative manner, allowing users to more easily manage the monitoring of their databases. Since the volume of information is also small, performance is increased.

It seems like a lot of the techniques presented in the AutoAdmin are pretty relevant to human data interfaces. The paper talks about types of recommendation systems, ideas that are applicable to materialized views, and algorithms for improving query performances. Furthermore, the paper actually says that a lot of the ideas presented have already been implemented in commercial products. It therefore seems like their ideas are directly adaptable.

From my understanding AutoAdmin does not support all the different types of optimizations that we've read about mainly because AutoAdmin only works from a small selection of all possible queries and operations. It would be impossible to implement everything given the small number of queries available in the framework. 


The PVD paper presents a system called PVD that allows for data scientists to know the limitations of any given interface design. For example, if a person wants to create an interface involving a dataset of a certain size, with certain client and server memory, then PVD can tell the user the expected response times of the interface as well as give suggestions on how to improve upon the input architecture. Doing this allows for the scientist to iteratively build faster on interfaces that have both user expressiveness and strong performance at the same time. Compared to past data vis products like Polaris (which is pretty good at performance but bad at expressiveness) and Vega-Lite (which is good at expressiveness but bad at performance), PVD attempts to get the best of both worlds.

It seems like PVD is an extension of the Physical Database Design Tuning section of AutoAdmin. The ideas presented in PVD are very similar to giving a user recommendations on how to build a better interface, which is exactly what that section of AutoAdmin is trying to do.


## yt2448: YY Teng
 
**For the autoadmin paper:**

**1. Summarize the key technique.  Describe the inputs, the outputs, and the key algorithmic ideas.**
 
Inputs: representative workload - SQL statements

Outputs: optimized physical configuration for execution

Key Algorithm: a what-if search algorithm that samples the database to generate hypothetical structures, and searches both top-down and bottom-up for the most efficient physical configuration. 
 
**2. What is its relevance to human data interfaces?   Can it be directly adopted?**
 
The self-tunning part of the system is almost entirely scaffolded underneath the interface. As described in Figure 1, the user interface side on the left does not directly interact with the tuning process, rather, it only receives the output - the physical design recommendation. It seems it can be directly adopted because of the separation from the frontend interface. The adoption simply requires a defined when trigger to invoke the underlying tunning. 
 
**3. Speculate why Autoadmin doesn't support all of the different types of optimizations that we have read about over the past weeks.**
 
Some of the previously read optimization methods require total materialization of a local set of data, while Autoadmin’s optimizer uses a scattered sampling method to generate hypothetical physical structures. Autoadmin also targets a fixed schema relational data model, rather than schema-last time series data model. The choice of optimizations is defined to focus on the relational data model for scalability, rather than the flexibility of data models themselves. 
 
 
**For the PVD paper.**
 
**1. Summarize the technical contributions.(what is main information/representation/technique that it builds on?)**
 
PVD is a co-design tool that bridges the gap between physical tunning and interactive visualization. To achieve this, PVD takes more input parameters that allow user to participate in the optimization process and define visualization via performance settings. The inputs PVD takes are not just query statements, but interface design specifications, optimization techniques, constraints on resources, and expected responsiveness. 
 
**2. Since it is a short paper, it lacks many details.  Speculate on its relationship with Autoadmin.**
 
PVD is built upon Autoadmin in a way that pushes the boundary between visual encoding and physical design. It enables visual specifications along with query specifications as parameters for optimizing performance through physical configurations. It blurs the boundaries between interface display and physical automation. 
