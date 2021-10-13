### Instructions

Use the following template and add your review at the bottom of the page.

```
## YOUR UNI: YOUR NAME

State the hypothesis, and technical contributions. (1-3 sentences)

State two strong points.  (1 sentence each) 

1. a specific technique, experimental design, writing style, etc
2. a specific technique, experimental design, writing style, etc

State 2 weak points.  (1 sentence each)

1. a specific aspect of the argument, technique, experiment, etc
1. a specific aspect of the argument, technique, experiment, etc

Detailed review: go into more detail about the ideas, techniques,
strengths, weaknesses, and areas of improvement. (1-2 paragraphs) 


The required reading was limited to simple charts and argues that 
the visual specification is precisely a query plan.  Pick and describe 
a modern interactive data interface (e.g., a notebook, dashboard, labeling 
interface, a product).  To what extent does the argument hold for it? 
Where is the boundary between database functionality and the interface?

```


# Reviews

## hp2565 Haoran Pu

 - Q1: User interaction imposes a challenging question about data retrieval for visualization: the most naive way would be to re-execute the query but it means there is the possibility to recompute a large portion of the same data as well as network roundtrip which further increase latency by bandwidth limitations. The first paper describes a translation between a visualization plan and relational algebra so that the visualization can take the advantage of relational database optimization. And the second paper models the "server-client" interactive visualization as a Markov model which is optimized by minimizing a latency function.

 - Q2.1: The strong point of the first paper is the recognization that interactive visualization can be reduced into a data querying problem, which means there are easy ways to leverage the optimization with solid performance. (such as a relational database)
 - Q2.2: I really like the justification of the "server-client" models for interactive visualization: if the dataset is not large enough that can only be stored in server, the client can still visualization it without optimization under little effort.

 - Q3.1: I am not sure if both papers are constructive: after reading the paper I feel like I understand the properties of that language but have no idea about its detailed specification for implementation.

 - Q3.2: For the second paper "client-server" model, it is quite clear that the model takes the abstraction from the actual information tunneling protocols (such as Paxos) which are required for implementation. I would like to see more if there is disagreement dissolvement among server-client interactions to also show the correctness of this schema.
 
 - Q4: One of the interesting observations is that the second model uses lots of "if-else" clauses to describe the optimization procedure, which sheds a possibility to solve the problem by decision tree problem where each feature is tunneling latency, CPU, memory, server computing speed as the features.

 - Q5: I will take wildly recognized interactive visualization library, D3, as an example: a D3 interactive system must take data input as "fixed", and then performing visual mapping, encoding, and interaction for a complete visualization. This means query must be one component of the data source(otherwise we have no data). However, given the generic property of D3(basically you can build whatever DV you want), the data source can also be both query input and inference input. One example can be visualizing audio where each time segment is mapped to some lexicons. In such case, there is no way for the database to perform the optimization (since text alignment of audio is mostly from a DL automatic speech recognition system) but rather an optimization which consists 3 groups (client, database query, inference system)

## yt2448: YY Teng
 
**State the hypothesis, and technical contributions.**

Hypothesis:   Traditional data visualization workflow is inefficient because the database and visualization tools are disconnected and redundant in a decoupled approach, resulting in unnecessarily repeated query, duplicated operations, and loaded memory process. 

Technical Contribution: A new approach Data Visualization Management System, presented in the form of Ermac, that introduces a direct workflow from raw data to viz using a declarative viz language and algebra queries that compile logical viz into physical viz. 

**strong points.**
 
1. Although the proposed system is simple and supports simple databases, the paper’s bigger picture is to envision a new avenue for future research, and [section 3]outlines a number of challenges and what solving them requires. The vision is strong and more valuable than the system alone. 

2. The distinction between Logical and Physical Visualization Plans not only addresses the problem space in correlation to how data models are perceived in history, but also adds layer to the insightful new approach which could look at visualization to approach both logical and physical data modes. 
 
**weak points.**
 
1. I wish there is more explanation to the five stages of the Logical Visualization Plan, and how they each correspond to the operator classes in the example given. The 1 to 5 arrows in Figure 1 were only briefly explained with very short phrases in parentheses. Perhaps it is due to my lack of knowledge, this part was quite dense and difficult to digest. 
 
1. It seems Ermac is built upon and borrowing from a few existing techniques, and the innovation is in the combination of them. However, it is not very descriptive in the details of related work it benefits from and what is the innovation it added to the existing work. It is a little hard to read in that respect. Again, this could be because I am an underqualified audience to this work. 
 
**To what extent does the argument hold for it? Where is the boundary between database functionality and the interface?**

When the underlying database and the visualization has an explicit relational mapping, this model seems to work well, for example - map display, photo album database and simple table-based database. When there is not too much data manipulation besides aggregation and labeling, the direct mapping between physical viz and logical viz can be linked seamlessly. However, if there are more complex data processing transformations required, it might be more challenging to compartmentalize raw data and map them to physical viz. The boundary between database functionality and interface is blurry. The number of layers of data transformation (or complexity distance) between raw data and interface display seem to determine the boundary. Here, the boundary is more of a degree than a line. 

## sc4917 : Samuel Coburn
For the first paper, the authors propose an integrated tool to create data visualizations directly from the data of a database through the use of a declarative language, drastically reducing the amount of operations calculated. For the second paper, the authors propose an online system capable of creating visualizations using declarative languages.

The significant portion of the first paper is the concept of a tool that can bridge the gap between retrieving data from a database and producing visualizations from said data. The paper makes a good case as for why this method is preferable over prior methods of visualization generation. The significant portion of the first paper is the attempt to streamline the development of online visualization tools.

One weak aspect of the first paper is the sparse amount of context provided in the related works section. From my limited perspective, I am unaware of the landscape in which the Ermac DVMS system was introduced, but it is not clear whether or not there are other significant research projects relating to the same topic at this point in time. One weak aspect of the second paper is the description of the need; again, from my perspective, it is hard to understand the significance of streamlining the process of development of the data visualization tools through this proposed system.  

As stated earlier, the first paper is centered around the proposal of a system capable of creating data visualizations directly from their source databases, reducing the number of redundant operations computed present in a segmented approach. The proposed system (called the Ermac System) is designed such that the user is capable of interacting with the database using a declarative language, which is then translated into relational algebra in order to compute the queries on the database. This approach is preferable to prior segmented approaches as users no longer need to retrieve the data and create the visualizations in isolation; both operations are streamlined, essentially cutting out the “middle man” so to speak. However, one thing I found confusing while reading this paper is the organization of the proposal itself. Having read the paper, it is unclear to me whether or not the Ermac System actually exists as a functional tool, or if it is merely conceptual.  

The second paper is centered around the proposal of an online system that attempts to streamline the development of online data visualizers through the use of declarative visualization. When examining the data flow graphs of visualization tools, the authors of the paper drew a connection between the data flow graphs and database queries. Using this knowledge, the authors attempt to find an optimization method for the online data visualization tools using the existing database query optimization methods. 

One modern interactive data interface tool mentioned in the first paper is the Python library matplotlib. Matplotlib is a library that allows for the simple creation of data visualizations within Python scripts. From the argument made in the required reading, I would say that the argument holds when describing matplotlib. To my knowledge, matplotlib does not provide the functionality to alter the data itself in the same manner as is possible in a traditional database.

## cab2299: Ciaran Beckford

Wu et al. find in related work that there is a gap in extant data visualization systems that are both “expressive” and “performant” as most systems are either one or the other. The authors hypothesize that using relational algebra queries and a declarative language, a new system can be created that fills this gap. The proposed Ermac system — a DVMS (Data Visualization Management System) — uses database optimization techniques such as lineage optimization to help the system scale with data while still being a responsive and interactive platform. 

The related works section gives clear examples of extant systems that perform very well in a certain area (scalability techniques through optimization) but are lacking in other areas ( techniques are too domain-specific) thereby highlighting the need for such a system.   

The use of the figure “Listing 1: specification to visualize election table” was very helpful in understanding the declarative syntax described in the paper.  

The conclusion was weak in the sense that it didn’t give enough emphasis on this design being the future of large-scale data analysis and visualization. 

There could have been more figures used to visually bring life to certain core concepts like “brushing and linking”.  

This paper was really interesting. Most of the systems/tools that we have investigated so far are visualization tools that ingest raw data, perhaps interface with the user in some manner, and produce visualizations. However, the proposed system integrates visualization directly into the database in order to reduce the redundancy of having both a DBMS and visualization tool as these two systems may execute the same operations. The authors presented two layers to their system: a logical visualization plan and a physical visualization plan where the former transforms user-defined declarative language into relational algebra queries and the latter takes that relational algebra and produces a visualization. The declarative language reminded me a lot of Vega-lite which I thought was very interesting. 

A dashboard product like Google Analytics produces all types of visualizations that would fall under this argument that visual specification is a query plan. You use metrics and dimensions to generate a visualization which underneath can be translated into a query plan. 

## by2297: Ben Yang

The hypothesis of this paper is that Ermac, a novel Data Visualization Management System (DVMS), improves upon past visualization systems by recoupling the tasks of retrieving data and rendering it through the use of common database optimization algorithms and the implementation of a declarative visualization language. The paper presents how Ermac's primary input is a Logical Visualization Plan (LVP), which is then compiled into a Physical Visualization Plan (PVP) (and subsequently into something that can be understood by a DBMS). Ermac can only create static visualizations, but also discusses future research directions such as dynamic visualizations - the paper gives a brief summary on how to go about doing so.

I thought that the example presented in the LVP section of the paper was well explained - listing 1 initially seems hard to understand, but the explanation afterwards breaks everything down line by line. I also thought that the section 3 explains very clearly how the work is easily extendable to a variety of research directions while also making clear how Ermac would improve upon related work through the multitude of citations provided.

I thought that the paper should make more clear why we prefer Ermac over existing visualization systems - the authors give a small summary of three major pain points in the introduction section, but more examples provided here would be helpful. I also thought that a discussion of quantitative optimization results for the PVP would support the paper's hypothesis that optimization strategies can be applied to great effect - the paper mentions that things can be optimized, but we are not given any notion of how good the optimization actually is.

After the paper mentions briefly the main drawbacks of keeping databases and visualization systems decoupled, Ermac is described as a system that can leverage data base optimization techniques to more quickly generate visualizations usinga declarative visualization language. In the LVP, Ermac splits up different operations in the data to visualization pipeline as class - operator clauses inside the LVP. Using only one or two facet and layer operations, Ermac can easily take data and present it in a clear histogram format. The paper also asserts that all computation strategies for all major logical operators were created, but due to space, were not explained directly. Lastly, the paper talks about applying Ermac to non-chart formats (lineage-based interaction), stronger recommendation systems, dynamic visualizations, and stronger results analysis.

A modern interactive data interface is Tableau. I would argue that the main hypothesis that all visualization specifications can be presented as an LVP is correct. Given what we know about Tableau and VizQL, in that platform, we are essentially transforming the data in discrete ways from the data to provide whatever visualization we need, which is very similar to the LVP that the authors discuss in today's reading. In the ideal world, there would be no difference between database functionality and the interface itself - humans should be able to directly understand the key inferences in the data just by looking at the database and create strong visualizations quickly from the database itself.

## kg2949: Kevin Gao

State the hypothesis, and technical contributions. (1-3 sentences)

Both papers address a similar problem, but offer different hypotheses and technical solutions to the problem. The problem that both papers try to solve is to optimize the generation of data visualizations on large-scale datasets that are too large to fit on a single machine. The first paper (Wu et al.) proposes Ermac, a system/language that converts visualization commands into database level commands and seeks to optimize data visualization by leveraging existing database-level optimizations. On the other hand, Heer et al propose a system based on a cost optimization function, where the cost is roughly ‘how expensive is each operation to run on a database system’.  

State two strong points.  (1 sentence each) 

1. (Wu et al): The system is well designed and helps the user explain by going through an example query, line by line. 
2. (Heer et al): The cost optimization is a good way to think about how to optimize what is possible a np-hard or unfeasibly complex system. 

State 2 weak points.  (1 sentence each)

1. (Wu et al): The description of the ‘facet’ operator could be better explained. 
2. (Heer et al): They make the assumption that the user will not interact with the visualization within moments of rendering. However, the stability of the system, should a user ‘fat finger’ the visualization shortly after rendering is not accounted for, nor does it go into details about what happens if this load process were to be interrupted or if a new command buffer were to be input. 

Detailed review: go into more detail about the ideas, techniques,
strengths, weaknesses, and areas of improvement. (1-2 paragraphs)

Both systems propose methods to solve the issue of providing large visual summaries for large datasets (those too large to fit on a single computer). Ermac seeks to solve this issue by creating a logical visualization plan that maps into a physical visualization plan, which can then be executed and visualization generated. The goal of Ermac is to leverage database-side optimizations for computing transforms and other such data-side operations on the database side, which reduces the strain on the client machine. This approach seems to be optimal for manipulating datasets where it’s expected that the user will be doing many operations on static data (such as zooming or panning around a smaller visualization), since the lookup cost for pre-computed data will be relatively low. On the other hand, Ermac seems to have a fairly high cost as it seems to try to compute any transforms operated on the table across all rows/values that exists. This will be faster for jobs where that data will be accessed, but there is also the possibility that such data might not be accessed. Additionally, I am a bit curious as to how Ermac might handle garbage collection, since repeated operations across a whole table can lead to a lot of new data being generated. Is it possible to fill up the entire offline data store, and is there a mechanism for Ermac to be distributed, so that it could scale to any level of storage/dataset size? I think that may be an additional field to cover with both systems, in how such data visualization systems might scale beyond the database level and into the cloud level.  


The required reading was limited to simple charts and argues that 
the visual specification is precisely a query plan.  Pick and describe 
a modern interactive data interface (e.g., a notebook, dashboard, labeling 
interface, a product).  To what extent does the argument hold for it? 
Where is the boundary between database functionality and the interface?
I would argue that while in theory all operations in a modern data interface could be modeled by the query plan model, in practicality the actual execution of some operations as a query plan are currently unfeasible to implement in such an interface. For example, let us consider a data notebook which features a script to run a neural network. One could abstract the neural network as a function create_neural_net(x), or create_neural_net_predict(x) similar to any other linear transformation, such as avg(x) or apply(f(x)). Both operations could have similar type algebras, signatures and semantics, but the process of training a neural network is very expensive. Such an operation, when used as part of a query plan, would egregiously limiting from a runtime/optimization perspective. While on technical semantics most notebook operations could be viewed as part of a query plan by formal semantics and equations, the actual runtime ramifications and real-world execution time would violate the spirit of such a statement.  


## sc4294: Shelly Cheng

**State the hypothesis, and technical contributions. (1-3 sentences)**

Many current viz systems retrieve raw data from a database and then use specialized tools to process and render the data to produce visualizations. The paper proposed to blend these two systems into a DVMS to make all db features available for viz.


**State two strong points.  (1 sentence each) **

1. The paper presents the Ermac systems, which blends the db and viz production
2. The paper uses a concrete example, i.e. the election, to walk readers through the Ermac systems

**State 2 weak points.  (1 sentence each)**

1. The paper lacked detailed evaluation or user research of why Ermac systems is better
1. The paper left too many open-ended questions in future research opportunity

**Detailed review**

The paper points out the existing gap in the separation of raw data retrieving and visualization production processes among existing viz systems. As a result, it introduces Ermac SYSTEMS, which has both logical and physical visualization plans. In the paper, researchers use a concrete example about elections to illustrate how the system works. However, it lacks detailed evaluation on why this system is better than others. 

**Whether visual specification is precisely a query plan? Where is the boundary between database functionality and the interface?**

I actually never thought about visual representation as a query plan before. In my past experience, data retrieving is only the initial part of building a viz, and much more thoughts are coming afterward: what should the viz encode be? What information should it convey to the readers? Users normally play with the viz once they retrieve the data, so it's not very intuitive to me how blending these two systems together can be helpful.

## cc4651 Chuhui Chen
Q1: Authors aim to solve the performance problems for visualization of a large datasets. In the first paper, Data Visualization Management System is introduced. It is designed to avoid redundant computations through implementation of various optimizations as well as reduce rendering latency by techniques such as  down-sampling etc. In the second paper, authors introduce a system which is designed to reduce latencies by data flow optimization.

Q2
1. Authors write future research opportunities in detail which most of the papers briefly explained.

2.The way authors lay out their design is genius. I see a trace of logical induction for each progress. 

Q3
1. I personally prefer comparison with numerical data to show the improvement in performance.

2. The related works are not well described in the first paper. 

Q4:
Papers discuss the performance issue of current visualization tasks regarding large databases. Authors realize the machine’s limited memory may not be able to capture all data. By combining the visualization and data processing together, the authors ' system, Ermac,is able to improve the performance by reducing latencies. 

Q5:
Draco is a great example. We can use aggregation functions in Draco, but not all database functionality is supported. We can’t create temporary table and use that for visualization. I would say database functionality is a super set of interface functionality.

## awy2108: Alex Yao

The hypothesis of this paper is that a Data Visualization Management System which generates SQL queries from a visualization specification language is both feasible to build and useful. Such a system bridges the gap between visualization systems and database systems, allowing the vis spec to directly encapsulate query functionality.

Two strong points:
1. Main conceptual points outlined in a concise manner. It’s clear why such a system would be nice to have and the general design of what it would look like.
2. Great simple examples. The sample vis spec and corresponding table provide a clear picture of each of the terms involved.

Two weak points:
1. While it’s super nice that a user can specify latency constraints, how much of that is enforceable? There are certainly user desired settings that are not achievable, should the computer instead tell the user what constraints are possible?
2. The logical vis plan grammar is kept deliberately simple, but it’s not clear how expressive it can be. If there is too much functionality lost compared to traditional vis systems, or almost no repeated work which can be optimized out, the motivation for Ermac is less well grounded. 

A functional DVMS could allow for highly optimized visualization generation, removing duplicate work across the database -> query -> vis system -> visualization stack. This vision paper proposes Ermac, a ~~Mortal Kombat character~~ DVMS system which includes a logical visualization plan spec language and a physical plan compiler. A visualization is specified using the logical language composed of operator classes and nested layers. This spec is evaluated into SQL queries by a compiler. The actual evaluation step can be optimized according to a set of known optimizations for removing unnecessary work. Overall, the work presents many idealistic claims which would be great if possible, opening the door to new directions of research (lineage linked views, outlier analysis, etc.). 

An example of a modern data interaction interface is Grafana, commonly used by companies to build real time dashboards of monitoring data. Grafana works on a time series DB setting and actually fits the model of DVMS very well. Users specify queries for their dashboards using interactive or SQL like syntax, and these queries are periodically run to refresh the data at different granularities.

## zl2891: Charlotte Li
Q1. The hypothesis of the Data Visualization Management Systems paper is that a system that links visualization interaction and database queries can optimize visualization generation and interaction as well as scale to very large datasets. It contributes to the field of data visualization in that it solves the redundancy of data processing on the database end and the visualization end. It also is more scalable to large data. 

Q2.  State two strong points.  (1 sentence each) 
1. One strong point in design is connecting visual encoding language with database query language to remove the redundant capacity of both. 
2. Another strong point is explaining the declarative visual language with a snippet of example code, which really connected the figure of charts and what goes on in the database

Q3. State 2 weak points.  (1 sentence each)
1. As mentioned in the research opportunities section, I think evaluating the proposed system on some of these possible extensions will make the argument that this system improves visualization performance really strong. 
2. I think moving the related work section towards the beginning of the paper might provide some more context and examples of the current state of visualization systems for some readers.

Q4. This paper presents a question in the current strategies of data visualization in that there is a gap between the databases that are providing the underlying data and the visualization interface providing the user interaction. This results in some latencies in visualization performance and constitutes a constraint for the size of data that can be visualized. The authors of the paper propose a system that solves this problem by providing a logical visualization language that can be translated into relational data algebras for querying and optimizing queries from the databases. It then proposes possible applications and extensions such as recommendations and smooth interactions of this system. This paper does a really good job in connecting the language of visualization to the language of databases, and it clearly articulates how these two languages translate with examples and figures. It would be really nice to see performance measures of applying this system in the extensions such as recommendations, which might also show the limitations of such a system as well.

Q5. The specific example I can think about is Observable notebooks, which is an interface that builds from the very basic building block level (specifying each shape on the page). The default visualization package in Observable would be D3. I think it hard to imagine D3 visual specifications as a query plan in the sense that visual encoding is not declarative but manually passed in for some basic calculation. A lot of preprocessing is usually required for the data that D3 cannot do within the language itself. However, I think some of the interaction on Observable such as search, or brushing can be easily translated into a query plan for the pre-built visualization on preprocessed data. 

## sl4922: Su Li

1. Wu et al. argue that the current decoupled visualization and database system has mant drawbacks(duplication of functionality, opportunities for optimization, limit by data size) and present a DVMS that fully compiles the end-to-end system.


2. 
  The design of parameter-based facet is great. It saves the possible duplication and also is flexible.

  Wu et al. uses section 3(research opportunities) to showcase the possible outcome Ermac can achieve if some of the opportunities are explored. (which are the tremendous opportunities for cross-layer optimization mentioned in the abstract)



3. 
  The explanation on the syntax should either provide more examples or be more detailed as the current example is confusing. In Listing 1, the authors mention lione 4 is sorting on x value and sum the value of y. It is not clear where Y is coming from. 



  The scales relation is a bit ambiguous in the paper. Wu et al. mentions that the day's attribute's domain([Feb, Nov]). However, a day's field should be date domain(eg. 10/12/2021). There's possible 2 explanation: either the day data is month[Feb, Nov] or the day data is being aggregated to map pixel coordinates. 



4. Rich contextual recommendation is a great research opportunity to explore but it can be accomplished by the a decoupled systems. The recommendation system(in the middle) will receive data statistics, user activity logs as well as the current visualization. In addition, the type of recommendation Wu et al. mentioned here is overlay recommendation, which can be done with the data and the visualization solely on the visualization side. 


5. Take an annotation visualization tool for example. In these kinds of tool, images are pre-annotated with models and human's task is to verify the location and type of such annotations and update them if needed. In this interactive data interface, the visual specification is very limited - the image will be one one layer and the pre-annotated detections w/ it's location are rendered on a separate layer. Beyond that, interactions specification cannot be planned at all. Since the user interaction here can be drag, drop, delete on different boxes and to different degree.

## cee2130: Carlos Eguiluz Rosas 

**Hypothesis and Contribution:** Wu et la. proposed a data visualization management system (DVMS) that allows us users to perform data retrievals (including transformations) and visualizations together. The contribution, named Ermac, removes the overlap done between both processes and, thanks to its applied occlusion filters, output-based downsampling, and client-server load balancing, it allows for the entire operation to be scalable. 

**Strong Point #1:** Able to clearly understand the mapping between the Ermac syntax and rendered visualization thanks to the walkthrough of section 2.1 "Logical Visualization Plan".

**Strong Point #2:** The paper offers research directions to showcase the "breath" of its value-proposition.
****

**Weak Point #1:** The indirect-related work (e.g. toolkits, declarative languages, and data-management techniques) could've been presented before introducing Ermac to better support the "gap and scalability limitations" claim that frequently mentioned throughout the paper.

**Weak Point #2:** No need-finding done to ask if this project is needed/wanted by target users.   
****

**Detailed Review:** Wu et al.'s contribution aims to remove to underlying redundancy users unknowingly encounter when retrieving data and visualizing said data afterwards. The authors explain how this "decoupled approach" produces duplicate functional processes and hinders the potential for "cross-layer optimizations" whereby a system would perform such both processes together/inline. Knowing this, the authors propose a system's framework, namely a Data Visualization Management System (DVMS), that affords it users with visualization capabilities integrated with the database via a declarative visualization language. To give readers a taste for this framework, Wu et al. create Ermac (system and language), which performs the aforementioned processes. To showcase its value, the authors present a sample query and go line-by-line explaining how each line ties in with it's corresponding output. This intuitive explanation helps the reader understand the logic behind the language and determine the where each line operates (e.g. data or pixel space). Although Ermac was meant to be a proof-of-concept, it shows great promise for future applications as the authors describe in the "Research Opportunities" section. Although there is little known direct-related work, the authors compare it's potential with that of industry tools, languages, and techniques, all of which could've been prefaced in the beginning of the paper. Finally, an argument can be said that the project requires some need finding to ensure its value to and adoptability by target users. I may use this tool in my professional work, but I would want for it to be perfected and curated to my (general) needs as an analyst/developer.  

**Modern interactive data interface:** draw.io

**Extent of argument:** The shapes, texts, diagrams that users interact with are queryable objects (stored as non-tabluar configuration data) that can be created, deleted, selected, and transformed. 

- When you create an object, an update-query is performed (i.e. add a configuration record) to add the record onto the global dataset.
- When you delete an object, a delete-query is performed to remove the record from the global dataset.
- When you select an area within the 2D space, a select-query is performed utilizing the boundary extends of the selected-area and lists (e.g. highlights) which objects were selected.
- When you perform a transformation on one-or-multiple objects, the query determines which properties are mutable (if multiple objects, then shared properties are only mutable) and updates the data accordingly.

**Boundary between functionality and interface: In my opinion, t**he boundary for this interface lies in the backend of the interface-operations, appearing right before the user executes one of the low-level query operations mentioned above that translates an afforded interaction to query-code.

## jat2164: Jeff Tao

**Hypothesis & contributions**

Wu et al. make an argument for a fully integrated database and visualization system, called a DVMS, writing that the existing decoupled approach with separate database and visualization misses opportunities for optimizing performance. To this end, they contribute a plan for Ermac, a system for declaratively specifying mappings from data to geometric objects and executing them against a relational database.

Moritz et al. similarly argue that conventional interactive visualization application involves a choice of where to partition computation and data fetching between client and server. Certain types of interaction, such as brushing, have strict latency requirements that make network roundtrips untenable. To this end, the authors contribute a system capable of dynamically shifting data and computation between the client and server.

**Strong points**

1. The proposal from Wu et al. does a good job of motivating the problems of the decoupled database/application architecture for interactive visualization applications.
2. The dataflow system proposed by Moritz et al. is very flexible (not coupled to a particular application architecture), with many promising future directions of study.

**Weak points**

1. In the DVMS paper, it's not established why the logical visualization plan is defined the way that it is. What makes this logical model the appropriate one? Does this model cover the space of static visualizations that we would want? What, exactly, are these 5 operator classes?
2. The proposal from Moritz et al. seems to lean pretty heavily on the prediction model working well in order to decide what data to prefetch. How accurate is prediction for interactive applications? Can it meet interactive-speed latency requirements? What happens when user interactions demand data not on the client that cannot be prefetched at interactive speed?

**Detailed Review**

Wu et al. divide the execution of a visualization from data to graphics into logical and physical plans. The logical visualization plan uses a formal grammar to declare visualization specifications. The logical plan is translated into five classes of operators which fetch and transform data, convert to graphics, and finally position and render the graphics. The physical plan realizes the logical plan via relational database queries. A major advantage of this technique is that since graphics are expressed as relations, the system can apply optimizations from databases to the execution of the entire program.

Moritz et al. describe a system that can shift data and computation between the server and client using a dataflow graph generated from a visualization specification, a latency model for memory/cpu/bandwidth limitations on the server/client/network, and a prediction model for future user interactions. The authors observe that latency is probably optimized when computation happens exclusively on the client and no data fetch is required.

**Visual specification vs. query plan for modern interactive data interfaces**

For Ermac, the visualization is a query plan only because the authors do the work to express the visual aspects of the application as a relational query. This is not generally the case except maybe for domain-specific extensions to databases (MongoDB, for example, can query geographic data and produce map visualizations). For example, most current web-based visualizations fetch data from the database, re-organize it in memory on the client, and use the in-memory representation to render graphics in a component-based or canvas-based rendering system. That there still exists a gap between visualization application semantics and what is directly expressible in a database suggests that DVMS may still have unsolved problems in the present.

## hz2653: Hazel Zhu
Hypothesis:
Traditional ways of producing visualization involves two separate stages: retrieving data from a database and using a visualization tool to render it. The separation of the two stages are computationally inefficient and functionally redundant, and a new tool is needed to solve this problem.

Technical contributions:
The paper proposes an integrated data visualization management system that allows the user to specify a visualization workflow which is compiled into relational algebra queries that are executed by the database. This DVMS boost performances of rendering and processing, and allows memory-based functionalities to be scaled to massive datasets. 

strong points:
1. I really like how Listing 1 is explained line by line in the Logical Visualization Plan section. Such an specific example gives the reader an opportunity to understand the specifications needed to generate visual objects from data.
2. The section about research opportunities highlights how the proposed system is able to fill certain gaps and how can the solution be explored further, which gives the reader a clear context.

Weak points:
1. It’s probably because of my lack of knowledge, but I find the section for Physical Visualization Plan pretty dense and difficult to understand. I feel that more concrete examples can be given to illustrate the facet operator.
2. The effectiveness of Ermac is theoretical rather than empirical. It would be better if more concrete examples can be given to show that people would prefer Ermac than the existing systems.

The two papers are closely related to each other. While the DVMS proposed in the first paper allows query execution to be done more efficiently to reduce the latency, the second paper focuses on reducing latency between the client and the database server. It is interesting to note that, as highlighted by the second paper, it is possible that what’s optimal for traditional query optimizations may not be optimal for dataflow optimizations, as sometimes reducing data size by filtering at an early stage of the query may results in more network round trips, which increases latency of the dataflow. 

I feel that we can use the query plan discussed in the paper to model common visualizations. Take Tableau and VizQL as an examples, VizQL is translating data and users’ instructions into queried content and encodings, and produce visualizations from them. This process is comparable with the LVP and PVP discussed in the paper today. Although the paper focuses on simple charts, more complicated charts should also be able to be modeled in a similar manner. However, it is also important to note that the query plan discussed in the paper is specially relational algebra query. Its applicability to queries for non-relational models would require further examination.  
