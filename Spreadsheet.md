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


