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


## hp2565 Haoran Pu

- Data inquiry directly based on database manipulation is challenging for domain experts who have few coding skills. Given domain experts are mostly dealing with spreadsheet-like data structures (view/excel), a data interface where users can retrieve and analyze data based on consecutive manipulation of the spreadsheet interface. Given programmer is still a minor proportion compared with domain experts, this is worth solving in the sense to make the database available to wilder audiences.

- The inherent problem is the expressiveness of the spreadsheet: direct data manipulation and viewing the corresponding result requires the language have at least the expressiveness of SQL query language, while spreadsheet seems to have lower expressiveness (for any spreadsheet result, we can have a SQL query to describe it) and all prior research can only show partial completeness. And this challenge shows the distinctiveness of this paper: it's the first one that shows a spreadsheet is expressive enough to model any SQL query.

- I like the detailed mention of the technical detail on the product and how a user can complete an arbitrary SQL query by the workflow of the interface. From a technical standpoint, it's sufficient to show why such implementation can demonstrate the completeness of the spreadsheet to SQL language. Weak point: unlike visual where there is an abstract language to describe the mechanism behind the product Polaris, this one does not have, which leaves the challenge on why such a solution actually solves the completeness problem, what's the pipeline process, and how to improve it in an abstract way.

- There are at least 3 characteristics:
    - it uses hierarchical layers of nested columns for the dense representation of the data, compared with the flattened structure in most SQL views.
    - If we posit this product into a succinct-visual spectrum (similar to GUI vs terminal), I would say this one has rich visual representation to lower the bar of entry but the manipulation is not efficient.
    - Limited space: the resolution of the screen is only at a certain level where any data display beyond the resolution can be truncated for efficiency optimization.


- The consecutive operations of the spreadsheet solve the query problems in some sense via divide and conquer, but it doesn't address the problem that sometimes the query is just not long but tricky to get the correct result. Although this problem is challenging to solve, we still have some primitive ideas: providing the intermediate query where the domain expert can ask database specialists to fix the tricky query part.

## sc4917: Samuel Coburn
The problem the paper is addressing is increasing the expressiveness of SQL query results in a manner both convenient and easy to understand for a user. The prototype presented in the paper accomplishes this by making the spreadsheet depict nested relational results to the user for their entire query. The problem is worth solving in order to increase the understanding and usability of a visualization interface for its users. 

The primary unique contribution of the paper is the method of visualizing query results by nesting query results in order to display a multilevel query in one visualization. As the paper mentions, the problem is difficult since it is tedious to define and implement the correlation between a singular data point and multiple data points. 

The strongest point of the paper is the proposed solution to the problem. Through the use of nested query results and a spreadsheet interface, the system outputs query results in a way that would be intuitive to a user. Having used Ultorg (the successor of the system described in the paper) myself, I can attest to the quality of the implementation of the solution. In my opinion, the weakest point of the paper is the small amount of subjects used in the user study. Only fourteen individuals participated in the study.

I think one of the primary unique characteristics of spreadsheet modalities is the ability for users to easily access and manipulate their data sets on an individual or general basis. For example, a user in Excel can easily change the value located in one cell, or they could populate a range of cells with a range of values according to a specific function determined by the user. Because of these characteristics, spreadsheet modalities give the users an unprecedented amount of control over the information stored within their dataset when compared to other modalities.

In my experience with spreadsheet modalities, I believe that it is difficult to filter the data in the same manner as you would in a query language like SQL. While filtering can be done in tools like Excel, the process of filtering a dataset is not as intuitive when compared to the process of filtering data using SQL. Giving the user the ability to filter the dataset in the same manner that they interact with the dataset in other functions (like updating the dataset or adding new columns) would increase the level of expressiveness possible with spreadsheet modalities.

## by2297: Ben Yang

This paper aims to reduce the knowledge overhead of interacting with databases in a visual sense to those without any knowledge of SQL. At the time of the paper, the main convention was to have non-technical users rely on restrictive form and report based interfaces, which essentially translated to queries that put great performance strain on the databases in question. Creating an interface that can level the knowledge playing field in terms of interacting with databases is a pretty important problem.

This contribution is unique because it is the first visual query system to meet the three requirements laid out in Liu et al, which are: query specification through direct manipulation of results, the ability to view and modify any part of the current query, and provide SQL-like expressiveness from the interface. The proposed system that satisfies these conditions, called SIEUFERD, was tested on 28 participants, and was found to be much better than Microsoft Access on the System Usability Scale. The problem is difficult because its hard to come up with a mapping that properly relates all query results and their corresponding expressions. Furthermore, maintaining SQL-like expressiveness including commands like joins and aggregations is also very hard (if only the simple SQL commands were required, then the problem of satisfying the other two constraints would be trivial).

The strongest point of the paper is the system overview, specifically the part where tasks corresponding to hard SQL-like queries are mapped to their technical implementation. The paper makes it very clear how to do all types of joins and aggregations with picture examples, which made this section easy to understand and well thoughtout. The weakest point was the user study, where the product was only tested on ~20 individuals. There should have been additional data collected to ensure the results proclaimed. Multiple usability metrics should have been used for analysis ontop of the SUS.

Compared to others, spreadsheets allow users to exert an extreme amount of control over individual data points and rows. In most other types of visualizations, the information is graphically encoded, which makes it hard to zoom in in terms of granularity. With spreadsheets, this is much easier to handle since we can reduce information load by simply removing and filtering for columns easily. Furthermore, manipulating data in spreadsheets compared to other types of SQL interfaces is much easier to do and requires no knowledge of SQL - just the basic ability to click a mouse and know some mathematical formulas.

Approximate Query Sampling could also be used in spreadsheet modalities. When using Ultorg in particular, adding more information to a specific data point also blew up each individual row in the spreadsheet to the point where even the second row couldn't be seen in the perspective. Perhaps filters could be automatically recommended or constructed based on past queries, combining the ideas from the papers that we read about for visualization recommendation. AQP would then help with reducing this information load even futher.


## hz2653: Hazel Zhu

What is this paper solving and to what extent is this a problem worth solving? (1-3 sentences)

This paper is trying to solve the problem that it is difficult for non-technical users to interact with database systems.  It is a problem worth solving because there is a large group of non-technical users who need an alternative way besides learning SQL that allows them to express complicated queries that manipulate data. Even for technical users, a system that allows them to directly manipulate data and view intermediate results of complicated queries would also help them debug their queries. 

What makes the contributions unique as compared to prior work, and why is the problem difficult?

The contribution of this paper is unique because the system introduced is the first to achieve SQL-like expressiveness from within a direct manipulation interface. This problem is difficult because even though direct manipulation interface such as Excel have allowed simple queries such as basic selection and filtering, it is difficult to express arbitrary combinations of joins, calculations and aggregations. 


What is the strongest point of this paper?  The weakest?

The strongest point of this paper is that it gives a very thorough examination of its query model that explains in detail how different queries are represented by the system. What I find particularly interesting is that for aggregation functions, the relation in which the calculated field is defined determines the level at which aggregate values are grouped, and such a representation allows SQL-level expressiveness of calculations. At the same time, its syntactical similarity to spreadsheet formulas allows non-technical users who are familiar with Excel to perform such calculations easily. The weakest point of the paper is that, although serving the non-technical users is one of the major motivations for the system, there is no user study targeting specifically at this group. For the formative user study that they conducted, only a limited number of users participated, and only around half of them are non-technical users who don’t know SQL. 


What are unique characteristics of spreadsheet modalities? (consider them in general, beyond the specific paper)

Spreadsheet modalities present data in a tabular format and allow users to view clearly how their manipulations, such as filtering, aggregation and sorting, transform data. For each step of calculation, an intermediate result can be viewed, and complicated queries can be broken down into simpler steps.

How could they be exemplified or improved upon beyond what you have seen/experienced so far?

I think it would be beneficial to incorporate simple visualization functionalities into the spreadsheet interface, just as how Excel supports creating simple charts from different columns. This would allow users to explore the relationship between different dimensions more easily, since sometimes s record can take up quite some space on the screen and it is difficult to see the relationship across different records. 

## kg2949: Kevin Gao

What is this paper solving and to what extent is this a problem worth solving? (1-3 sentences)

The broader task that SIEUFRED attempts to solve is to make effective database query systems more accessible to the average user. Specifically, they point out that the typical state of the art method at the time of writing (and still is today) involves writing database queries (normally SQL) in a programmatic manner. This method has a steep learning curve and restricts more complex queries only to the more initiated. SIEUFRED attempts to democratize the query-construction barrier by creating a visual database-query system, where users use a spreadsheet like interface to complete database queries. 

What makes the contributions unique as compared to prior work, 
and why is the problem difficult?

Bakke et al. refer to several categories of prior work and draw their differences as follows. Firstly, he mentions visual text based queries, which the difference is that SIEUFRED is not a text based system. Additionally, systems that base themselves on a flat table of primitive results cannot handle nested queries, a modality that SIEUFRED is capable of handling. Algebraic systems do not account for associativity, however SIEUFRED does. Direct manipulation queries are not expressive enough, however SIEUFRED is more expressive and can cover all queries in SQL92. Finally, he notes that other overlay systems are not expressive enough, and that SIEUFRED is the first system to achieve arbitrary expressive enough based on query-result representation. This is a difficult goal to achieve because one gap between requirements R1 and R2 is not always clear, in that R1 is the results of a query and R2 allows for manipulation of the query by the results of a query. 

What is the strongest point of this paper?  The weakest?

I think the strongest point of the paper is both the expression of the business need (a requirement for users to have easy access database query systems for the layman and not centralized to only specialized database architects), as well as its effective conveyance of the success of SIEUFRED in allowing analysts to effectively create queries and visualizations. I found particularly convincing the user who said that ‘in two hours I was as familiar with SIEUFRED as I was with SQL after hundreds of hours’. This may be colored by the fact that I did get to work with Ultorg, the descendant of SIEUFRED, but also got to experience the much cleaner interface. I think the weakest part of the paper however, is that there wasn’t much delineation between the status quo (using ‘export to Excel’) on a more traditional business intelligence platform or building a more efficient ‘export to Excel’ function, instead of building an entirely new database query system. Additionally (and this is my experience with Ultorg/SIEUFRED), I noticed that Ultorg/Sieufred do not appear to have any inbuilt functionality for shifting columns (doing time shifts for instance). While this may not work because of the invariant that each column reflects a column in a database table, it does limit the amount of functionality that can be used through SIEUFRED and other spreadsheet database systems, since I was unable to set up time lags to perform an ARIMA model (for instance, when I tried to build such a model for Part 2 of A3, I was unable to do so because AirTable did not support lagging columns). 

What are unique characteristics of spreadsheet modalities?
(consider them in general, beyond the specific paper)

I think one of the most important characteristics of a spreadsheet modality is that it allows for data queries/interaction while being able to get instant feedback from the data, as well as a very low interface/data barrier compared to more traditional language-based query methodologies (in which the query-data feedback loop is often divorced by a lack of insight into the data at the time of writing). Additionally, I think that spreadsheet modalities have the benefit of being able to act more intuitively and operate directly on data and see how said results would impact the data (especially with respect to formulae), which are not normally achievable in normal query systems. 

How could they be exemplified or improved upon beyond what you
have seen/experienced so far?

Specific to SIEUFRED (and noted with my A3 prompt), there are certain queries that one can make that still break the ‘use later results earlier in the query’ requirement R2 as stated in Bakke’s paper, and fixing that would be great. Overall, I think that while spreadsheet modalities in general do have a lot of impact, I think many more ‘pure’ data-spreadsheet systems could do with adding more intuitive controls that exist within Pandas and Excel, such as the ability to do time-lags and direct lag operations on the data. By limiting the user to only same-row and summary operations on columns, the user loses a lot of expressiveness and restricts the range of operations and insights the user can get from the interface. 

## cab2299: Ciaran Beckford

Q1: There is a gap between interfacing database systems with its user. Databases often require programmatic knowledge of a data manipulation language like SQL which makes it difficult for non-technical users to query the system, so they must rely on tailormade interfaces that can be “restrictive”. The popularity of Excel amongst analysts and others in the business world demonstrates the power of spreadsheets and this paper tries to close this gap through their spreadsheet data interface model.  

Q2: The paper’s SIEUFERD system combines three rules plus nested result visualization into one system. Rule one states that queries are specified through direct manipulation, rule two requires a mapping between the query result and query representation, and query three enforces SQL-like expressiveness. Much of the prior work has systems that combine one, two, or three of these criteria, but this system combines all four. For example, visualization systems like Tableau cannot display nested results in its visualization. Being able to display nested results allows the system to display one-to-many relationships, something with which Tableau and Gneiss suffer. Thus, SIUFERD satisfying all three rules with nested results claims to be the “first to achieve SQL-like expressiveness from within a direct manipulation interface based on an overlaid query/result representation”. 


The strongest point of this paper was explaining the three rules and how SIEUFERD seeks to pass each rule. The weakest point of this paper was the related works section. I would have liked to see more of how SIEUFERD situates itself with other data visualization systems that use spreadsheets as their query representation. The paper briefly mentions Object Spreads but it is unclear if this is the only dataviz system that utilizes spreadsheets. 

With spreadsheets you can (usually) directly edit the data, annotate the data with highlighting, bolding, italicize, etc; filter and sort columns; perform aggregation functions like SUM or AVG over a column; generate some visualizations like bar charts; employ the use of lookup functions. 

The paper touches upon this in the last sentence, but you cannot currently edit the underlying data which is the ultimate goal of direct manipulation. This is one of the main qualities of using a spreadsheet, so this improvement (if possible to implement) would greatly align the system with them. 

## jat2164: Jeff Tao

**Problem**

Query system usability is a long-standing problem: either users must know how to write SQL, or a custom form-based interface must be developed for every unique database schema. The authors seek an interface that would allow non-expert users to query relationships between tables.

**Significance**

This problem is probably long-standing due to the wide range of choices in possible designs for query building interfaces. The crucial insight that the authors make is that if the query structure is encoded in the result, then the result interface can be directly manipulated to change the query, enabling the user to perform an iterative process of query refinement, viewing intermediate results along the way. Concretely, the results are encoded in a nested table layout, where the nested table headers exactly model the nested query structure. The authors also choose to focus on a spreadsheet model, observing that the spreadsheet form-factor is very popular and usable by non-expert users. 

**Strong & weak points**

The nested table and spreadsheet design is inspired, and the user remarks in the first part of the evaluation reflect that. Personally, having used Ultorg, I find myself a believer in the system as well. Sieuferd takes an act of programming that is usually quite difficult (composing joins and group-bys in a normalized database schema to author complex queries) and makes it very easy. The direct manipulation interface encourages confident exploration.

The weakest part of the paper in my opinion is the mapping from the spreadsheet interface to SQL queries. I felt that the Query Model section did not convey a precise definition of how SQL queries are formulated from the user's actions.

**Spreadsheet uniqueness**

One of the most unique aspects of spreadsheets has been observed in the Javascript component framework community recently. Spreadsheets are *reactive* programming interfaces, meaning that they provide immediate feedback by recalculating dependent cells in the spreadsheet when a dependency cell changes. Reactive programming has become a hot topic in user interfaces recently because reactive component frameworks (React, Vue, Svelte, etc.) all leverage this idea to make developing highly stateful, interactive interfaces dramatically easier.
## CC4651: CHUHUI CHEN
Spreadsheet is the most common way to present data in real life. However, it is not as expressive as SQL query since many manipulations are not supported. This work makes a bridge between spreadsheets and SQL query which presents the data in a natural way while providing more available manipulations.

Authors mentioned 3 requirements, 1.Query specification through direct manipulation of results.2.The ability to view and modify any part of the current query, including operations performed many steps earlier, without 1 redoing subsequent steps or departing from the direct manipulation interface. 3.SQL-like expressiveness from within the direct manipulation interface. In addition with unrestricted nested results as desired property of this type of work. The prior works which support direct manipulation often miss some of the above requirements. For works which meet all those requirements, they don’t support direct manipulation.  I think the difficulty is due to the limited expressiveness natural of the direct manipulation interface. It is hard to turn a complex query into a series of user interactions that can be logically connected. 

The most important feature of a spreadsheet is its interpretability. The columns and rows design make it very easy to read without any formal training. The second property is its support interaction among columns such as using multiple columns to derive new information which is exactly what analysts need. From a data analyst’s point of view, spreadsheets are the perfect format. It provides enough functionality and readability while dropping all unnecessary manipulative options. 

I don’t think there is a need for improvement. The current spreadsheet is good enough for its simple and clear structure and the current SQL supports complex query and efficiency in data storage. Depending on the task, the user may prefer one over the other. The main concern for me is the necessity of making spreadsheets more complex. If we have to teach people how to use SQL like spreadsheets, then why not use SQL query instead? There is a bargain between user-friendliness and expressiveness. Spreadsheets is on the one end and SQL query in on the other end. My personal experience tells me that users will prefer only one of the attributes rather than sacrifice something they most desire for the other.

## cee2130: Carlos Eguiluz Rosas

**Problem and Worth:** There is a sizable population of non-technically proficient users who know less coding than their peers and/or continue to use restrictive form- and report-based interfaces that do not afford them the ability to create complex queries required to perform their work. The lack of usability has been addressed in other interfaces, in particular spreadsheets, however, they lack basic database functionalities which limits their work. The authors note that there is a need for a more usable and complete interface that not only addresses the challenges mentioned above but also aids them, visually in this case, with understanding the data information/transformation flow that’s abstracted in existing systems. 

**Contributions:** Starting with the first contribution (R1), prior work has focused on helping users operate on the data via queries as opposed to helping them directly manipulate the data. Users weren’t able to directly manipulate the data they wanted, rather they had to express the manipulation “abstractly”, whether in code or via buttons so that the data could be manipulated. Regarding the second contribution (R2), query manipulations would perform “one-and-done” -ly, which means that the results would be immediately presented, and undoing changes to fix or view a transformation done mid-step would be a challenge. Doing so within existing interfaces isn’t always possible as they either don’t allow for incremental query operations or have no way of affording this due to the lack of direct manipulation techniques. Moving onto the third contribution (R3), to compete with SQL, the interface would essentially have to support all (or most of) the commonly used operations that SQL does which is already difficult because the interface would have to come up with a way to hide all those low-level operations in high-level operations. 

**Strongest Point:** The strongest point is found within the controlled study where the authors highlight that “database querying is hard, but can be made significantly easier using a direct manipulation interface”. This one summary sentence underscores and presented a solution to the challenge that the aforementioned user population face. 

**Weakest Point:** The weakest point, personally, was the use of Microsoft Access as the only competitor to this tool. It may be possible that Access was the predominant data querying interface at the time of publication (2016), however, I think it would be interesting to read about how SIEUFERD competes with other interfaces and whether the general population would genuinely adopt the interface in their work for specific cases. 
 
**Unique Characteristics**
- Direct manipulation, which allows users to incrementally operate on the data directly thereby allowing users to view changes as they’re made. 
- Direct reference of values, rows, and columns within data so that no query operation is needed to refer to them beforehand.
- Color-coded values, rows, and columns to visually see what data will be manipulated at the time of execution and point to where an error has occurred.
- Expressive enough to formulate low (count) and high level (filter by) query operations using buttons or formulas

**Improvements** 
The following two suggestions are based on what bothered me when I tried learning the system (feeling bothered is fine but there is a way to minimize it) and would like to see in the future (up to team and roadmap):
- Better educational content on how the joining can be shortcut-ed and fully expressed via the fields table and join-by button, and how it’s somewhat possible to move fields within the tightly nested structure of the table (e.g. move to root)
- Visualizations other than a bar chart that can be visualized within a single view. If no other visualizations can be made, then finding some way for users to get “creative” with bar charts would be interesting (e.g. make them stacked, color code them if some field(s) fails conditional, etc).


## sc4294: Shelly Cheng

Q1: This paper provides a spreadsheet-like solution to directly manipulate nested relationship results. It allows users to query specification through direct manipulation of results, and the ability to view and modify any part of the current query without departing from direct manipulation interface, and SQL-like expressiveness. 

What makes the contributions unique as compared to prior work, 
and why is the problem difficult?

Q2: It is the first visual query system to meet all three alternative requirements in a single design. General spreadsheets lack basic database functionality such as joins and views but are very usable and versatile. Bakle and Karger's work specifically wants the system to satisfy R1, R2, and R3, while many of the prior work only focus on one or two aspects.

Q3: Strongest: the paper provides a very thorough analysis on how to use this system. It also has a very clear categorization of prior work and demonstrates why this paper is very unique compared to other work. 

Weakest: There're only 28 users who participated in the user resereach, which is a small number in my opinion, especially the paper is designing a new interface/software.

Q4: Spreadsheet uses table format, which is one of the most common ways to store data in daily life. It's very intuitive for users to use and manage the data. Most people have to learn it in elementary or secondary schools.

Q5: More visualization features other than a bar chart. It will also be nice to have some card views for multicolumn form since the whole screen might only be able to fit one record.


## yt2448: YY Teng
 
**What is this paper solving and to what extent is this a problem worth solving?**
 
This paper solves the direct manipulation problem bridging SQL query and data outputs. The problem is worth solving because complex queries are difficult to construct and modify in SQL without direct data feedback from the system; and the users are forced to think in SQL logic gymnastics when they are really interested in data. A system that supports direct manipulation would collapse the gap between SQL and data, maintain the expressiveness of SQL but enable control and feedback directly from data. 
 
**What makes the contributions unique as compared to prior work, and why is the problem difficult?**

Simply put, prior works have not yet satisfied all three direct manipulation requirements the authors put forward (1)query specification (2)view and modify (3)SQL expressiveness.
First, it is difficult because it needs to find the suitable interface format. Traditionally data output is visualized in either form or diagram format, with relational databases displayed side by side. The separation between input and output is not suitable to support direct manipulation. The authors innovated with nested table spreadsheet format. 
Second, although algebraic interface is expressive, it is difficult to modify previous operations in algebraic direct manipulation. The previous steps are usually lost or locked in place. 
Third, some existing interfaces support some direct manipulation operations but not all, calculations and binary operations must be configured using SQL scripts. I would argue for the last point, Sieuferd only partially filled the gap, because the formula in spreadsheet is arguably not very direct in interaction, a half-way separate interface, and it does not support all the operations. 
 
**Strong points:** First, The related work section did a great job demonstrating the gaps between prior works, and reasoned for the design decisions the authors made to fill the gaps. More details of this is described in my answer to the previous question. Second, section 3, interface design and user interaction design are very clearly illustrated, the figures are very helpful and detailed to demo the interface system.
 
**Weak points:** Although it might not be the main focus of the work, the paper does not sufficiently present underlying system architecture. It does not talk about how/when data is accessed and retrieved, scalability issues, and performance issues. The system seems to be successful to support single user, complex query in small-medium databases; but beyond this use case, there are more questions to be asked.
 
 
**What are unique characteristics of spreadsheet modalities? (consider them in general, beyond the specific paper)**
 
1. Visualization = physical data. There is no line between data viz and physical data, I/O feedback loop is in one format. This is the key reason for a suitable format to support direct manipulation. 

2. spreadsheets are expressive in data operations, allowing filter, annotation, sort, aggregation decisions made while viewing the data.

3. Spreadsheets can be expressive in showing data relations, specifically in the case of nested columnar attributes. However, if tables are not nested but planar joined, the relations can be easily lost.  

4. [related to point 3] Spreadsheets are not good at showing fat tables. If too many columnar attributes are included and not well organized, it is difficult to understand the potential interesting query opportunities in them. 

5. [related to point 1] Spreadsheets are not expressive in showing data summary and overall trends. Unlike data visualization, spreadsheets display raw values (sometimes simple bar charts), therefore, all the values are treated in equal visual encodings. It is difficult to visualize trends beyond sorting. 
 
**How could they be exemplified or improved upon beyond what you have seen/experienced so far?**
 
The interface currently auto joins the tables in a database using equijoin. On the left hand menu, users can click on the + next to each table names and understand the relational connections between tables, how they are nested and joined. The nested tables are also expressed once users create perspectives with the table to explore. However, advanced users may wish to have more control over how tables are joined. For example, some queries may require theta joins or joins between attributes that are not conventional but specific to the task. Although auto joins are very fast and easy, there is a tradeoff between common use cases performance and advanced user control.


