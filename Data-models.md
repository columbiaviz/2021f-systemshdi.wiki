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

## sc4917: Samuel Coburn

A data model is a model which describes a given set of data and the relational qualities amongst the data itself. Data models can describe data in multiple ways. For example, the relationships between models can be described in a hierarchical manner or in a relational manner.

An example of a data set that does not fit into the types of data models explained in the paper would be corpus data used to create word embeddings. This kind of data set is typically represented using one-hot vectors and sparse matrices, which would not fit into any of the model types described in the paper. With this kind of data, the one-hot vector is the closest thing to representing a “query”, as the vector would describe the representation of a single word from the data set. 

The challenging aspect of non-relational databases is the ability to translate the data held within the database into an understandable and digestible format (like a table). A benefit of using non-relational databases is that non-relational databases provide adaptability to the developers, allowing them to tune the database functionality to their specific application in a manner less restrictive when compared to relational databases (for instance, the use of graphs).

The type of data model used to store the data is crucial in determining the functionality and presentation of the data interface design. When using a model like a relational database, the data interface can easily provide detailed information to the user. The user can easily generate queries using a language like SQL, and the data interface can present the information in a tabular format. If using a non-relational data model, it is more difficult to have the same level of expressiveness (as described above). A widely known example would be the website for IMDB, the internet movie database. The underlying model type of IMDB is a relational data model. As such, the website supports simple searches on the database and it is capable of retrieving the necessary information and presenting it to the user in a digestible manner.  
