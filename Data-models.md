### Instructions

Over the next several weeks, you will practice writing paper reviews similar to
reviews written for research paper submissions.  [The readings list page](https://columbiaviz.github.io/2021f_w6998/papers) 
links to some "how to review" papers.   If in doubt, compare with alternatives/related work.

This review will be for the required **Instrumental Interaction** paper.

Use the following template and add your review at the bottom of the page.

```
## YOUR UNI: YOUR NAME


What is a data model?  

What is an example of data today that would benefit from a different 
data model than those discussed in the paper?  
How is it (or how should it be) queried?


What makes non-relational models (such as JSON or graphs) challenging to support?
What are its benefits?

How does the underlying data model affect the data interface design (such as
its expressiveness, interaction design, task-appropriateness) and/or the 
interface's underlying language?  Construct an example to illustrate your point.

```


# Reviews

## zl2891: Charlotte Li

Q1. A data model is a system that determines how data are categorized based on their attributes and how data items relate to each other. 

Q2. An example of data that is popular in the current day is natural language data, which cannot exactly be captured by either a relational or a non-relational data model described in the paper since there are layers of relations between phonetics, morphology, and semantics of any natural language, and the utterance of natural language is not always regular. I imagine querying natural language in the current era focuses on a particular level of natural language (usually lexical), it would be interesting to see how either semantics or phonetics can be queried. 

Q3. Non-relational models such as JSON and graphs are hard to support for a few reasons. For one, because Key-Value Stores such as JSON allows semantic heterogeneity in data records, it is hard to write processing queries for it. Another reason is that the complexity of non-relational models makes constructing views for the data model hard. The benefits of the non-relational model is that it allows more freedom in free text data that users can input by themselves, and it also doesn’t have restrictions such as existence dependencies. 

Q4. The underlying data model will affect the data interface design in several ways.
1. Retrieval: data retrieval differs based on the data model, and having different retrieval methods not only impacts the performance but also determines how data can be manipulated (such as aggregation, grouping etc.), which corresponds to the expressiveness of the interface language.  
2. Relational vs. Non-relational: while relational data directly points to tabular layout of data interfaces it might be restricted in presenting data in a node-link diagram. Thus, the underlying data model also restricts the possible interactions of an interface and in turn also restricts the type of tasks that can be performed with the interface. 

A particular example that illustrates these points is VisQL and the underlying relational data model that it supports. VisQL is largely designed for tabular layout of data graphics and it is hard to imagine using it for node-link data. It also has some restriction on how aggregation can be performed as well as restriction on hierarchical data. 
