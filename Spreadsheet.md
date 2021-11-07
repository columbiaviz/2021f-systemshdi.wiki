### Instructions


```
## YOUR UNI: YOUR NAME

What is this paper solving and to what extent is this a problem worth solving? (1-3 sentences)

What makes the contributions unique as compared to prior work, 
and why is the problem difficult?

What is the strongest point of this paper?  The weakest?

What are unique characteristics of spreadsheet modalities?
(consider them in general, beyond the specific paper)

How could they be exemplified or improved upon beyond what you
have seen/experienced so far?

```


# Reviews

## sl4922: Su Li

1. This paper is trying to solve the problem where the standard way to interact with relational databases is through SQL query while there is a consistent need to interact through other simple ways, like Spreadsheet. 


2. Bakke and Karger listed out three primary requirements. R1 rules out ones without direct manipulation. R2 requires the ability to view/modify any part(including previous ones) of the query without redoing the whole process, which rules out the ones with Algebraic query representation. R3 requires expressiveness within the direct manipulation interface, only few prior work pass this requirement. In addition, Bakke and Karger also requires the system supporting nested results so that the query result encoding multiple parallel one-on-many relationships can be shown in a single result. None of the prior work satisfy all three requirement.



3. 
- strong: The survey of prior related systems is very thorough and the categorization of them makes sense. The clear categorization in the table helps reader to understand why this work is unique compared to prior work.
- weak: How to do sorting in the nested relation should not be omitted in the paper. Bakke and Karger mentioned that sorting based on relation fields works. This is a new functionality that does not exist in sql query since you cannot directly specify "Order By table1". It would be helpful if they explained the logics behind sorting based on relation and whether the order of labels in the relation matters.

4. 
- Direct display in the process where intermediate result are displayed as well as the initial data. 
- Ability to modify/remove any part of the query.
- Joins are usually expressed in a tree like structure.

5. Nested result display takes a lot of space and in some case, one screen can only fit in 3 records. Therefore, visualization, especially bar chart is not very beneficial in this case(since it requires scrolling and bars are distant). I am not sure the exact reasoning behind adding simple bars into the row.


## zl2891: Charlotte Li

Q1. The paper is solving the issue with the learning curve and limited accessibility of relational databases due to the need of coding knowledge to interact with these databases. This is a problem worth solving because being able to provide direct and simple manipulation of a visualization that corresponds to a database largely expands the accessibility of databases and reduces the learning curve. 

Q2. The particular contribution of SIEUFERD is unique in that it balances the tradeoff between accommodating all possible queries that can be expressed with SQL and allowing users to incrementally build up queries incrementally and manipulate results directly on the visualization. This is difficult because complex queries (such as complex aggregates, correlations, one-to-many relationships) are hard to be directly mapped to visualization and translated to direct manipulation.

Q3. The strongest  point of this paper is the specific almost tutorial-like explanation of the system and the proof that the system is expressive as the SQL language. This shows that this system can really achieve the goal of an expressive direct manipulation interface for databases for people from any level of experience. The figures also give a very concrete example of how the system is used. On the other hand, I think the weakest point of this paper is in demonstrating the context in which the system can be used. While the paper conducts both a formative and a controlled user study, and proves that a direct manipulation interface improves the experience with database querying, I think it would be helpful to provide actual use cases for this system.

Q4.I think an unique characteristic of spreadsheet modality that other visualizations rarely have is the complete display of individual data points with all of the information such data points might contain. Such a display in turn allows calculation such as aggregation and filtering to be done on the data very easily and visibly (I think this is the reason why Excel is popular too). This feature might be lacking in a lot of other visualization modality which emphasize the use of shapes. 

Q5. As mentioned in other comments, spreadsheet modality takes up screen space linearly proportional to the size of the data due to its display of all possible data points and their relevant information on the screen. I think an interesting approach to solve this problem would be sampling data points while the final calculation is being built and being able to hide or expand data points. 
