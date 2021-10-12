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