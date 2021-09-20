### Instructions

Over the next several weeks, you will practice writing paper reviews similar to
reviews written for research paper submissions.  [The readings list page](https://columbiaviz.github.io/2021f_w6998/papers) 
links to some "how to review" papers.   If in doubt, compare with alternatives/related work.

This review will be based on the Polaris paper as well as the section in Stolte's thesis.  Yea can treat them as a single idea.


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

Stepping back, VizQL is not the only visualization language.
So what criteria makes a language good?   Consider the concepts from
the multi-level task typology when answering.  (1-3 sentences)

```


# Reviews

## ew2493: Eugene Wu

blah blah blah

## hp2565: Haoran Pu

- Q1: The common usage of relational databases enables the mass collection of multidimensional data (both numerical and ordinal). Given the large data column and various (types of) features, most of the analyses are exploratory and have a preference for a fast prototyping cycle. For this paper (VizQL algebra), the system tackles this problem via a rigorous definition of data querying via a set manipulation, the visual arrangement of graphics corresponds to that algebra, and a pre-defined selection of data encoding that supports primitive statistical analysis.

- Q2 Strong Point 1: In terms of the data manipulation algebra, `nesting` is not a direct result of the standard set manipulation (Cartesian Product + Complementary) but it's so intuitive in the sense of relational database (Food Type <--> Food) that introducing such algebra at least intuitively solve the problem of `visualizing two ordinal variables in the same axis`.

 - Q2 Strong Point 2: Another feature that I believe is quite strong is the recognization of visualization patterns, (Ordinal-Ordinal, Quantitive-Quantitive, Ordinal_quantitive; with data algebra) as well as the existence of effective visualization for those patterns in some primitive statistical analytic tools. Given such predefinition, although it cannot solve the auto-visualization in an arbitrary manner, still it is quite effective when the choice of the encoding is primitive. (bar, plot, color, line, etc)

 - Q3 Weak Point 1: Given some primary case studies, it is quite clear that the paper lacks the measure of effectiveness such as users' acceptance. Although retrospectively up to now we know the application of this algebra is extremely successful (Tableau and its predecessor Polaris), still providing some basic user testing comparing with similar products might be helpful to understand the effectiveness of this algebra when this algebra is in the primary form.

 - Q3 Weak Point 2: I like the introduction of visual encoding of ordinal variables (as it is not obvious) but something that can be improved is to provide some analysis towards about which encoding is effective at which situation. At least from the human perception level, some encoding works better than the other (e.g. change of area is less perceived than a change of orientation), and the choice of color can also affect perception (either ordinal, continuous, or nominal). Some analysis towards how to automate such choice of encoding into design and implementation might be clearer.

 - Q4: It is quite clear that such algebra works quite well when the data is relationally organized, which is also its predicates. However, it is quite clear that such algebra is not effective on un-relational data (such as rows of nodes and edges with various features) because the data manipulation and arrangement are drastically different. Given the wild interest of non-relational data analysis (Social Network Analysis), one area we might ask/improve is the possibility to extend the similar logic to the graph data to fit the needs. In addition, please note that this paper only provides the solution that `seems to work`, based on the success of Tableau with very few justifications. At least in terms of understanding, `why those layer arrangements are successful in perception level` is also important for designing the next generation visualization algebras. With those in mind, comparing different schemes can be one of the future works.

- Q5 There are things of must and things of good to have:
    - Must: All `how` parts except the `encoding`. After all, without the data wrangling tools, we just cannot make visualization.
    - Good to have: For `encoding`, given we cannot program arbitrary selections, the choice of the subset shall be consistent with `why`: for example, when a user's intention is to `browse` the difference (`connection`), the algebra shall recognize this and provide a corresponding visualization to fit the criteria, given the selection of features. (one choice might be to apply color with high contrast to encode different types of products to see the difference of trend.)


## sl4922: Su Li


* Q1 - The paper present a system to specify the visualization and a tool(Polaris) utilizing the system to support the interactive exploration of multidimensional relational data. It takes in formally specified table configuration, and offers the user options of graphic of individual components, marks(encodings of records) and retinal properties of the mark(color, size, etc.). With the produced graph, it also supports deriving additional fields, sorting, filtering, brushing and tooltips, and undo and redo.

* Q2-1 - The idea of merging nominal and ordinal data and merging qualitative and interval is great. Even though they are different types, they do not differ in terms of visualizing. 

* Q2-2 - Using algebra to formally declare table configurations is an interesting idea since it helps the user communicate and evaluate table configs simply and declaratively.

* Q3-1 - section 6 in the first paper is trying to explain how it handles the data and the figure 5 is confusing the reader. This part can be better illustrated if the author analyze an actual example along with its sql query.

* Q3-2 - result section needs more explanation and information to support.


* Q4 - The analyzed scenarios need additional information to support its argument.

  * In both scenarios, there should be metadata provided to help reader understand why certain actions are taken. For example, in the 7.1 scenario, upon knowing the need to cut expense(not limited to marketing cost), the CFO should not start to explore the relationship between marketing costs and profit by product type and market unless the CFO knows the marketing costs is a major cost - either the CFO knows this information beforehand or discovered this after producing a bar chart of costs by category. 
  * In addition, in 7.2 scenario, the reasoning behind fig. 7a needs additional explanation on why the user will reach the conclusion. 



* Q5 - They should be atomic, meaning they should support "manipulate" and "introduce" from the "how" functions separately so that the user can chain them to complete a task. In the case of VizQL and its P-entry(Month:January) means select all records, and filter on Month==January, the query is not atomic and certain feature cannot be accomplished with it. For example, if the task is to aggregate sum of profit for all Januaries, then VizQl cannot handle it. 

## cc4651: Chuhui Chen

* Q1.In the first paper, the Authors introduce Polaris, an interface based on the Pivot Table interface that creates relational query results through a set of graphical displays in order to analyze multidimensional databases.  In the second paper, the Authors introduce a set of rules (Algebras) to construct tables. 

* Q2.1)Authors show Polaris provides a series of graphic displays on different scales to help users analyze the data in the database.

     2)It is a huge step from a pivot table interface where data is stored in a spreadsheet to a graphical one where correlation can be easily found.

* Q3. 1) One thing I have doubts about Polaris is its performance when dealing with large datasets; This “rich and expressive” set of graphical displays can be very costly for a regular machine. 
      2) The scenarios used to demonstrate seem too artificial that hurt the authors' credibility.  

* Q4. In the first paper, the authors improve the pivot table interface where trends can be seen through graphs such as bar graphs .etc directly without any statistical analysis. Each visualization can be split into 4 tasks. 1) selected records are gathered from the database.2) Partition the records into layers and panes. 3)combine panes. 4) render and compose layers.  A great drawback of this design is the performance issue when the large, high-dimensional dataset is involved because the current architecture treats each level independently.  In the second paper, the Authors develop a formalism to analyze how visualization can be explained through his algebra. Every table can be classified into sets that contain p-tuples which is an infinite sequence of p-entries - the basic element in his system. 

* Q5. A good language should be able to address all attributes under the manipulation sections listed in the multi-task level typology paper since those are actually part of the query. Without them, many queries can’t be visualized. Encoding is also necessary because it creates mapping and visualizes data.  Everything except derive under the Introduce section is optional. It is essential for users to derive new information. But things, like add a placemark, are welcome but not necessary. 


## yt2448: YY Teng

Q1-
Hypothesis: Exploration of large multidimensional datasets needs to support rapid interactive change in both what and how data is displayed. 
Technical Contributions: An interface system, Polaris, that “generates a rich expressive set of graphical displays” through three components: “Table Algebra”, “Types of Graphics” and “Visual Mapping”.  In a higher and more general level, the paper also identifies what a system should have to support large data exploration: demands for display, characteristics of tables and a set of operations.

Q2-Two strong points.
1. The paper not only built a system but also introduced a framework of thinking that is inspiring and generalizable for other researchers considering data languages topics.
2. The paper does a good job in introducing related works and prior concepts before diving deep with them. As a reader without a strong data background, I was able to learn the foundational terminologies (retinal, relational, ordinal vs. quantitative, dimensions vs. measures) and become interested in the train of logic building up to the authors’ contributions. 

Q3-Two weak points.
1. Although the authors identify “multiple display types” as one of the demands, the proposed system focuses only on table-based display characterized by x and y table axes. The illustrated displays show some diversities, however, leave room for future works to cover more of other display types that do not fall into x,y axes. 
2. The paper does not establish a measure of success for data exploration. The “Results” section is not a rigorous user testing that evaluates how well Polaris works, but some examples of use cases. 

Q4-Detailed review: 
The “Overview” section presents a set of system framework guidelines that are insightful and impactful beyond the proposed system and contribute to future revenues of research in the field. I become really interested in those sub-points because they inspire me to think about the compositions of data visualizations and the purposes of languages. This is strong point #1, yet also related to weak point #2. In order to propose a robust set of guidelines, the authors should expand more on them to answer the following questions: (1) Where do the demands, characteristics and operations come from? (2) Why are they important to a successful data exploration? (3) Are they comprehensive or could there be more to be discovered? 
I observe that the authors probably based their findings on related works and commonsense. I think one of the possibilities to better answer these questions is to introduce a user-centered design approach. Since large dataset exploration is an existing challenge, there is an opportunity to observe, inquire and draw insights from real-world user practice. This method would provide a solid evidence base for the guidelines, and help establish a measure of success for data exploration interface systems. It could also inform a rigorous study design and user testing for the “Results” section.

Q5-
Multi-level Task Typology argues that a good language should simultaneously support multiple levels of tasks in “whys”, “hows” and “whats”. The proposed VizQL language, if evaluated against the criteria, supports search in the mid level “why: explore” and query in the low level “why: compare”. It does a better job in covering multiple “manipulate” and “introduce” tasks categorized in “hows”. However, I would argue that it does not support the high level tasks in the “consume” category, such as “discover”. 


## yl4897: Yuzhao Liu
Q1:
This paper introduces Polaris, a multidimensional relational database interaction interface, that is able to effectively visualize multidimensional data by transforming and categorizing the pivot table attributes into either ordinal or quantitative. It provides enrich visualization functionalities by utilizing table-based displays.

Q2:
Strong Points: 
1. The authors categorize the fields in a database as either nominal, ordinal, quantitative, or interval. Polaris converts transforms all those categories into ordinal and quantitative to reduce the dimensionality. This is the key of visualizing multidimensional data.
2. Polaris is able to derive additional information or fields based on its original data. It enriches and extends its functionality towards data analyzing and visualization.

Q3:
Weak Points:
1. Polairs might be able to effectively construct visualization for databases that have small number of dimensionality. Yet, the authors didn’t point out its visualization ability on high-dimensional database. Sometimes there are more than three or four factors that needed to get involved in the analyzing process. 
2. The quickness of processing database is not stated. All the examples illustrated in the paper only have small-size chunk of data. For modern dataset with millions or billions data points, it may undergo severe performance issues.

Q4:
Polaris is a multidimensional data interface that meets the general demands including data-dense display, multiple display types, and exploratory interface. Unlike others, Polaris uses the table structure to effectively display the data. Here, the authors use table algebra to demonstrate the mechanism of Polaris. Upon the structure construction, Polaris enables its users to use retinal display on the data to further enhance the multidimensional data analysis.  

Although the performance on large-volume data set of such a table-based visualizer is untested, future work on may get involvement of hierarchical structure of data cubes. 

Q5:
Among the “how” section, manipulation on the data takes quite a mount of time when dealing with data visualization and data analysis. Certain user requirement requires combination of multiple manipulation operation. A good language needs to accommodate these whole sequences of operations to properly perform the following visualization section. It also needs to be easy to understand since users need to “enjoy” the process of exploring the whole coding process or visualizing interface.

## sc4917: Samuel Coburn
The papers read for this assignment were focused on the data visualization tool Polaris and its underlying mechanics in creating its data visualizations. Unlike existing tools at the time of these papers releases, Polaris’s novelty lies within its approach to interfacing with large multidimensional databases, specifically in its use of algebraic formalism in order to construct tables for the user. Stolte, along with his co-writers, believes that this approach to table creation in Polaris allows users to manipulate their data and create visualizations easily and quickly, which he describes as to the data analysis process.

Stolte’s paper does not describe an experimental design as much as it describes his tool Polaris and its underlying functionality. Through the extensive description of Polaris and its functionality, its novelty is expressly clear, especially given the time at which this paper came out. The same is true for his description of the algebra behind Polaris in the fourth chapter of his thesis. In this portion of his thesis, Stolte lays the groundwork for his algebraic foundation, providing explanations for the properties and operations that are possible on sets of data within Polaris. 

Although Stolte explains in detail the function and novelty of his tool Polaris, he does little to give context to the shortcomings of current visualization tools at the time. While he mentions the use of n-dimensional data cubes, it is not clear why the algebraic method, despite its uniqueness, is the preferred method of table generation. Additionally, Stolte uses the “Results” section of his paper to provide example use cases of Polaris. It would have been preferable to provide the results of user studies, as it would give insight into the reactions to the tool from the individuals that are most likely to use it. 

As stated earlier, a large bulk of Stolte’s paper is devoted to the explanation of the tool Polaris, specifically its features and functionalities. Stolte describes the user interface, which allows users to create and view data visualizations from large data sets. Users are also given the ability to view their data in a table format. One main focus of Polaris that is reiterated throughout the paper is its exploratory interface, which allows users to manipulate and reorganize their suite of malleable data visualizations. This functionality is crucial to the design of Polaris, as Stolte argues that having malleable data and visualizations allows for data analysts to intuitively complete their work. Polaris’s data visualization tools are powered by algebraic table formulations. Instead of using the commonplace n-dimensional data cubes of the time, Stolte’s algebraic formulation provides a mathematical approach to table generation, one that is translatable to the query language SQL. As mentioned earlier, Stolte’s algebraic approach is a clear strength of Polaris and his paper. The translation of the algebraic formulation to SQL is an intelligent workaround, and it is something that likely paved the way for the future of data analytics. Despite this, I believe that the paper could have given more context as to why the algebraic approach is fundamentally better than the previous n-dimensional data cube method. Additionally, Stolte and his fellow writers could have given insight into data analyzers reception to Polaris in the form of user studies, rather than giving hypothetical use cases for Polaris. 

Following from the readings, I believe that a visualization language is defined by its ability to encode data and aggregate/manipulate said data. Having completed Assignment 1 at the time of writing this review, these were the operations I found myself doing the most when using both data visualization tools. Having both of these elements and having them be easy to understand and utilize will make for a “good” visualization language, in my opinion. 


## hz2653: Hazel Zhu
I’ll be answering Q1-4 with a focus on the first paper (Polaris), and Q5 on the second paper (VizQL).

Q1:
Hypothesis:  In order to perform exploratory analysis on large multidimensional datasets, an interface that allows users to create and change dense graphical representation is needed. Polaris is such a tool that enables users to construct visual specifications from table-based graphical displays and generate relational queries from them.
Technical contributions: The paper examines the characteristics that a system should have in producing visualizations for large,  multidimensional datasets, and explains in detail how Polaris is able to satisfy the purpose with its underlying computational and visual frameworks. 

Q2:
1. The structure of the paper is clear: it gives an overview of the related works before delving into details of its own system, and offers an analysis on what makes its system different from the prior works after that, which makes the picture complete.
2. I like the illustration of Fig.2 which exemplifies all the aforementioned table algebra operations and gives a concrete picture of how such operations can be transformed into potential visualizations 

Q3:
1. When reading the paper, I was interested by the idea of how analysts can “incrementally” (1) construct complex queries and receiving visual feedback when using Polaris. Although the paper does indicate such a characteristic in section 6 and 7, I feel that this characteristic can be highlighted more, such as showing how intermediate visualizations can potentially help users optimize the quality of their queries (to get more accurate data) other than changing their visualizations based on observed trends. 
2. The discussion section can provide more details. For example, instead of saying that the system has “reasonably responsive performance” (13), some quantitative results would help.

Q4:
Given that the paper was published almost 20 years ago, it is fascinating to see how a visualization system back then provides the bedrock for popular visualization systems nowadays. The idea presented in this paper is convincingly contributional given its analysis of the prior works and their limitations, and the presentation of its idea is clear in terms of structure and illustrations. However, I feel that the paper can pay more attention to the rationale behind their definition of a good visualization system by providing more concrete user studies. For example, in the discussion section, the paper says that “our experience has been that the query response time does not need to be real-time in order to maintain a feeling of exploration”. Such an assertion without evidence can feel weak in addressing their performance issues. 

Q5:
A good language should be able to satisfy the needs of the users in creating visualizations. Therefore, it must be able to provide the methods, as the ones listed in the “how” part in the multi-level task topology, with its language. Other than that, it should be able to express the purpose (“why”) of the users to a certain extent, so that visualizations for different purposes can be constructed in various forms automatically without being specified by the user. For example, a line graph instead of bar chart can be automatically generated for two quantitative dimensions to explore the causal relationship between them. 

## kg2949: Kevin Gao

State the hypothesis, and technical contributions. (1-3 sentences) <br> 
This paper does not have a scientific hypothesis. The purpose of this paper is to present a novel data visualization system known as Polaris. Polaris is unique in that it is meant to leverage table-based organization to extend the pivot table interface in creating business intelligence/data visualizations. (It’s also worth mentioning that this system was designed in 2002, where the field of visual data queries was much less mature than it is in 2021). 
<br>
The second paper introduces and expands upon the relational algebra introduced in the Polaris paper by offering a more technical and deeper analysis of the properties and applications of the visualization algebra. 
<br>
State two strong points
<br>
1. Strong Point 1: Polaris uniquely allows for the application of pivot table interfaces into visual data (non-coded) queries.
<br>
2. Strong Point 2: The relational algebra used to define operations in Polaris allows for a formal definition of all operators/tables used. 
<br>
<br>
State 2 weak points. 
<br>
1. Weak Point 1: One limitation of the Polaris visualization is that it can only support two variables per visualization 
<br>
2. Weak Point 2: As noted in the formal algebra, the z-axis of Polaris must contain ordinal operands. In our modern context, a data scientist may want to leverage quantitative operands as the z-axis, such as evaluating the impact of a hyperparmeter during hyperparameter tuning. 
<br>
<br>
Detailed review: 
<br>
It should be noted that many readers in the current day era (2021) will likely lack experiential context around the technological and market ecosystem at the time of this paper’s publication (2002). Presumably given the novelty of Polaris and many of its concepts as presented in the paper (in 2002), the field of non-coding data visualizations was a lot less mature than it is at the moment this review is written. Consequently, it is likely that many common features that this author takes for granted in his experience with the modern-day data-visualization ecosystem may not yet have been developed yet at the moment of this paper’s publication. We observe that the use-case of Polaris appears to have been to create a data-visualization system that allows users and analysts to carry out data analysis operations without needing to resort to coding a solution, similar to what the user might need to do in order to create a visualization in VizQL or MatplotLib (in Python). The benefits of this paradigm are obvious- coding is a learned skill that  typically requires significant amounts of specialized training whereas graphical data analysis systems are much easier for the layman to grok and begin building their own data visualizations. <br><br>
	Experientally however, many of these visual database systems end up being difficult for more technically-oriented users to understand or use, owing to the drastically varying design paradigms behind each unique graphical data interface. The analogy can possibly be easiest expressed by consideration of major programming languages - while syntactically there may be significant differences between programming languages such as Python and Java, conceptually they are meant to achieve similar things and have similar paradigms in their design. However, graphical data visualization systems often have drastically different underlying paradigms (such as using Graphs to build database queries in OneTick, Click+Dragging to build similar queries in Tableau, et cetera), which due to the lack of industry consensus regarding the underlying paradigm leads to dramatically different ‘syntaxes’ and methodologies for accomplishing similar objectives. Stolte notes that his product offers the ‘extensive ability to drill down and roll up data’ as justification for its benefits over a competing product VisDB, which has a differing paradigm that appears intended to offer the end-user as broad a view into the data as possible. While the more conventional narrow focus offered by Polaris may be viewed as a feature by Stolte, end users who want broader views of data might disagree with his assertion as to the ‘benefits’ offered by Polaris. <br><br>
	Finally, it should be noted that Stolte presents a formal algebra that underlies the design decisions made in building Polaris. The algebra makes sense in the use-cases as associated with Polaris, but also opens avenues of inquiry that highlight the weaknesses that the algebra has under certain use cases and illustrate how competing companies or researchers might present new paradigms to design new products to follow other identified market niches. For example, Stolte notes that under his current algebra, the z-axis must remain defined by ordinal features. One could easily imagine a use case where a end-user may want to view the z-axis as a product of a numeric continuous feature (for example, adjusting hyperparameters in a neural network) in which case another researcher may come up with an entirely different algebra or paradigm to solve the a problem. Finally, to the best of my knowledge the underlying algebra in Polaris is not the current industry standard for graphical data visualization systems (in fact, I don’t believe there is one but I may be corrected), highlighting the earlier raised issue that such drastically differing design paradigms may lead to learning fatigue and a disjointed skill-ecosystem. 
<br> 
<br> 
Stepping back, VizQL is not the only visualization language.
So what criteria makes a language good? 
<br> <br>
	I believe that a language is only as ‘good’ as it can optimally create a solution that fulfills the ‘why’ task as outlined in Munzer’s task typology. Consider for a second the extreme example of esoteric programming languages such as Whitespace or Arnold-C. While it is theoretically possible to accomplish any business goal with these languages (as they are technically Turing complete languages), it would be comically unfeasible to implement any significant system in Whitespace. For a user seeking to implement Google’s internal networking infrastructure, Whitespace would be an utter failure of a language by Munzer’s why criteria. However, for a user looking to have fun (Munzer’s enjoy reason), writing a simple program in Whitespace for the sake of amazing friends would make Whitespace amazingly successful. Similarly, we can extend the question of the utility of a language in the business world to the same ‘why’ criteria. Programmatic visualization languages (such as Matplotlib) and possibly raw Python might be successful when the goal is to develop custom visualizations when budget and time constraints are not an issue, but would fail when accounting for these factors. Similarly, pre-built visualization systems such as Tableau might be wildly successful in that it allows analysts who have no programming experience to create data visualizations, but might fail when a particularly custom or unique visualization is called for. 

## zl2891: Charlotte Li

Q1. This paper presents an interface called Polaris (now Tableau) for exploring multidimensional large data sources through connecting the formalization of data sources into dimension cubes to graphical visual representations. Specifically, table algebra is defined in this paper to formalize the manipulation of data dimensions for transformation into visuals and to inform the queries from databases. One of the biggest contributions of this interface is that it combined statistical analysis and data visualization, which made exploratory data analysis much more effective. 

Q2.
1. While the formalism can be very abstract, showing figures of the actual interface product and connecting components of the formalism to elements in the formalism is very helpful for understanding the logic behind the formalism.
2. The formalism mainly focuses on normalizing a large set of different attributes of data into a single set that can be translated into an aspect of visualization, which seems very effective in presenting more complex data.

Q3.
1. The constraints in layering data points might prevent user from being able to explore more continuous changes in different data sources (I am thinking about time series specifically, even though the author did suggest exploring animation for layer to allow this.)
2. I am personally a little bit lost with the idea of accommodating levels of details in this formalism, and would appreciate more demonstration. 

Q4. In general, I think it is well illustrated that this formalism is especially effective in combining complex dimensions of data and directly translating them into simple sets for visual encoding as well as databases querying. I can imagine this to be extremely helpful for data exploration when it requires the back and forth between selection of specific data and testing out different visualizations of the data. I also think that the formalism is well presented with logical set definitions and diagrams that demonstrates the logic. One drawback I am thinking about, from reading about the formalism and experimenting with Tableau, is that this formalism becomes less effective when heavy calculation is needed for data wrangling before dragging data fields directly into the shelves. The specific example I am thinking about is when you need to find averages through several different data dimensions. Through defining the dimensions with the formalism, aggregation of data becomes more automatic and it is harder to manual define the calculations needed. I would love to see the animation aspect of the layering as well as possibly more mechanisms for data wrangling. 

Q5. I think a language is effective when it allows precise but free access to data that is needed (fulfilling the search part of the typology); It should be able to be directly encoded into elements of visualization (for the encode part); It should also allow varies manipulations of the data and consequently the encoded visualization to happen smoothly and non-contradicting (manipulate part of the typology). Lastly, it should provide a streamline from input data sources to output findings or visualizations.

## by2297: Ben Yang

This paper presents the hypothesis that for the current landscape of datasets (i.e. extremely large datasets), spreadsheets and charts won't do for exploratory tasks. Furthermore, analysts also need to be able to iterate fast on visualizations to work with these large datasets. Therefore, the authors of the paper present a visualization framework called Polaris that uses a new type of algebra and extends the Pivot Table to provide these features to scientists and analysts.

The paper (and Stolte's thesis) describe the Polaris algebra clearly and concisely, defining both the basic operations that one can do, while also describing how the different types of visualizations (ordinal vs quantitative, etc.) relate to the algebra as well; I could not find any glaring flaws in this section of the paper and thesis.
I also liked how the paper took some time to describe how database objects can be created in SQL language - devoting an entire step-by-step section to this allows the reader to understand what the software is doing even if they only know SQL queries, and also allows them to compare the software to other workflows.

I found the actual UI design of Polaris to be ugly compared to modern standards - however, the paper was published in 2002 and also it seems like Polaris eventually evolved into Tableau (the main author ended up becoming a VP for Tableau).
I also didn't like how the paper only showed two examples of Polaris in action - I would have wanted to see more than just three separate screenshots in each example; also, the screenshots were hard to read and understand what was actually happening.

The paper states multiple times the main purpose of Polaris and that it is better than preexisting data visualization software, but it doesn't seem to describe why its better than other software even in the Related Work section. For example, the Related Work section gives some examples and tools in list form, but doesn't descibe what Polaris does better. If these points were explored in the paper, the reader would have a better understanding of the current landscape of dataviz software. Furthermore, while the algebra and generating database objects sectiosn were useful, there is never a discussion of what makes the algebra better than other preexisting ideas. Again, the paper has the same problem of not comparing its technical contributions well enough to others in literature, making it less strong overall. Aside from these issues, it seems like Polaris ended up being a good software regardless (AKA Tableau), so in retrospect, these are simply writing style / clarity issues.

A visualization language is good if it can properly capture the "why," "how," and "what" of whatever task is needs to be done, which are exactly the conditions proposed by the paper from last week. To answer all the questions in Assignment 1, I found myself framing all my tasks in this manner, and found Tableau easier to use than Vega-Lite simply because I was able to find the "why" and "how" equivalent tags in Tableau much faster (given its better UI design). 
## tc2963: Tiffeny Chen
- The hypothesis of this paper details the contributions that Polaris makes. Polaris is an ‘interface for exploring large multidimensional databases that extends the well-known Pivot Table interface’. The novel technical contributions that Polaris is its ability to construct visual specifications to allow for better querying and data visualization [‘succinct visual specification’]. 
Strengths:
1. The writing style is very logical particularly from section four of generating graphics to data transformations, it makes sense specially to order 4.2 Type of Graphics where it details the different families (ordinal-ordinal, ordinal-quantitative, and quantitative-quantitative) before it delves to the more granular data transformation and visual query operations.  
2. The paper gives great detail in terms of distinguishing how this technique is differentiated from Wilkinson’s system being the data models serving as a tool for multidimensional relational databases instead of not relational data models like Wilkinson’s system. 
Weaknesses:
1. A weakness of this technique is its inability to apply CUBE operations because of its assumption that sets of relations partitioned in each table pane do not overlap, whereas for Polaris there can be overlap between relations partitioned in separate panes. 
2. A weakness of this technique is that it can’t necessarily be used with all databases with some limits to the size. In section 8, it details that there have been use cases where queries can take several tens of seconds for large databases [but still functional within that constraint]. 
-Detailed Review: feels weakens the intent of showcasing the contributions that Polaris offers as a multidimensional relational databases tool. I think this argument could have been strengthened in set up of related work. It delves briefly into specifications of related systems like Mckinlay and Livny, but it doesn’t delve deeper into the advantages and disadvantages of each system and what findings Polaris uses for its own techniques beyond expanding upon differences from Wilkinson’s in Section 8. This decision may have been done to keep the paper more readable with greater brevity to focus on explaining the graphics, data transformations and visual queries. 
- Languages: It’s crucial for a "good" language to fulfill the manipulate functionality of “how” a task if executed to enable the users to fulfill the “why” with the “what” encoded data. Ultimately, the language must be intuitive, thus functional, in order for users to create their needed visualizations and powerful enough to conduct necessary data analysis. 

## cee2130: Carlos Eguiluz Rosas

**Hypothesis + Technical Contribution(s)**: 

An effective system for querying, analyzing, and visualizing multidimensional relational databases is one founded on relational table algebra that extends pivot tables to offer "rich [and] expressive" graphical displays that afford the user with a seamless and interactive data exploration. Using the aforementioned table algebra, such system can allow user to build complex relational queries, and coupled with an exploratory interface, the system can visually describe multidimensional data in several types and graphical displays. 

**Strong points**

1. Walking through every key component of the interface (e.g. axis shelves, layer shelf) in different examples and explaining the practical reasoning behind their design. [Section 3]
2. Given that this is a system/artifact paper, it's great to have visualizations that complement mathematical concepts which the paper does in relating each set/transformation operation to Figure 5 step-by-step. [Section 6]

**Weak points**

1. While the paper does mention some real-life use cases (e.g. Stanford lab study), it fails to mention any user-study or concrete data to backup the claim of Polaris being a useful tool for addressing the needs of it's intended audience. [Section 7]
2. Even though the authors mention wanting to research the system's database performance in future studies, this system-paper would've benefited from that inclusion to give it's readers an idea of how it's performance ties with being able to render multitudes of graphical displays for big data. [Section 9]

**Detailed Review**

Around the time of its publication, the authors of this paper present an innovative tool that allows users to explore and describe multidimensional datasets using rich and expressive graphical displays to aid their analysis as they transition from one (graphical) operation to another. Built upon relational table algebra that one of the authors describes in his doctoral thesis, the tool presents us with a user-friendly interface that extends traditional pivot tables into insightful visualizations. The authors dedicate a large component of the paper to the interface's description where they breakdown how each component supports all kinds of multidimensional data (e.g. comparative and multivariate), and desired data-interaction (e.g.  brushing over a select number of points in a scatterplot) thanks to their table algebra. As someone who's mathematics background is a bit rusty, their step-by-step walkthrough of set operations and visualizations allow for someone like me to understand how Polaris graphically interprets operations (e.g. show quarterly sales for list of products). While there's no limit to how imaginative/expressive these graphs could be, the authors showcase a select number of visually-appealing graphs whilst reminding us of how all this is plausible by extending the pivot table. Although the paper argues for the tool's practical applications, the paper lacks references to any prior user-study to validate its acceptability and the limitations it might have. While the paper does well at highlighting the tool's novel technical contributions to the field of HDI, this system's paper's lack of additional reading material (e.g. performance, user-study) hinder's what could've been a great paper. 

**Criteria for a good language**

I would argue that a visualization language is considered good if it can breakdown complex operations into basic operands (e.g. small tasks like select and input) such that when coupled and nested with other operands, the sequence forms an expression equal to that of the complex operation, and vice-versa. At the same time, I feel like such a language must also expressible and understandable with common words such that anyone can talk or write it.

## jat2164: Jeff Tao

**Hypothesis & Technical Contributions**

The implicit hypothesis of the Polaris paper is that the Polaris interface and the algebraic formalism underlying it effectively enable data analysts to conduct complex, interactive data analysis. Stolte et al. contribute a novel formalism for visual specifications called VizQL, construct a drag-and-drop interface that constructs VizQL expressions, automatically map fields in VizQL expressions to graphics, and finally map VizQL expressions to SQL statements for query execution.

**Strong Points**

1. The categorization of how types of graphics correspond to field type (ordinal-ordinal, ordinal-quantitative, quantitative-quantitative) and variable independence seems useful and generalizable beyond Polaris.
2. The VizQL formalism is well-defined and clearly explained. I especially like the visual demonstration of the nest operator, as it was not immediately clear from the description what it was useful for.

**Weak Points**

1. The results section of Polaris looks at two case studies of exploratory data analysis with Polaris, but does not have any data to establish that Polaris is actually effective at this task besides that the two case studies were completed successfully.
2. The Polaris paper does not directly explicate how different shelves in the Polaris interface map to the generation of VizQL expressions. This seems like a crucial point of connection in the paper and its absence greatly diminishes the value of introducing the VizQL formalism in the paper.

**Detailed Review**

The best part of the paper is probably sections 4.2 and 4.3. 4.2 presents a useful and transferrable categorization of visualizations and their relationship to the variables that compose them. I especially like how each category of graphic is classified in terms of the typical task that a viewer is performing when looking at such a visualization (e.g. for ordinal-ordinal graphics, the viewer is trying to understand trends in function f(O_x, O_y) → R by looking for visual patterns in the result marks). Section 4.3's survey of different visual mappings for marks and what type of data each mapping is good for also seems to be generalizable to contexts beyond Polaris.

I have many criticisms of the presentation of this paper. I feel that it does not devote enough attention to the problem that it purports to solve (interactive analysis of data), instead laboring for over half of its length merely to describe a system that was built. What makes Polaris more effective at enabling interactive data analysis compared to its contemporaries? What is the benefit of the VizQL formalism, how are its expressions constructed from the Polaris interface, and how is it used to construct SQL queries? Is issuing a separate SQL query for each row/column/layer index really the best that we can do? If someone were looking to reproduce Polaris from this paper, it doesn't seem to me that they could easily do so. Furthermore, there is no study of the effectiveness of the Polaris system besides the two case studies, and no data to substantiate that this system is better.

Section 8 contains much of what I'd hoped the rest of the paper would expand upon. In needing to distinguish Polaris from Wilkinson's work, this section motivates what makes Polaris an interesting research project. I especially like the comparison of VizQL to Wilkinson's table algebra. Ultimately, the authors admit that they do not know whether their system is better than Wilkinson's, which is in line with my most major criticism of this paper.

**What makes a language good?**

We talked in class about other works using classification systems such as Brehmer and Munzner's typology as "completeness tests": if a system can express all of the parts of a given typology, that's evidence that it is at least as powerful as preceding systems. In the case of Brehmer and Munzner's typology, a visualization language ought to be able to express the full range of "how" types, as these correspond directly to queries. However, in the same way that not all programming languages are equally "good" despite all being Turing complete, visualization languages might be further distinguished by what affordances they provide, what sorts of use cases they make easy to express, how they can be optimized, or what additional tooling can be written on top of them.

## sc4294: Shelly Cheng

**Hypothesis and technical contributions**

Polaris is an interface for exploring multidimensional databases that extends the Pivot Table interface to generate a rich, expressive set of graphic displays directly. It uses an algebraic formalism involving the fields of the database to build tables. 

**Two strong points**

1. built upon a formalism for constructing graphs and building data transformations
2. incrementally construct complex queries, receiving visual feedback as they assemble and alter the specifications


**Two weak points**

1. The paper lacks user research study
1. The paper also lacks performance evaluation (researchers valued effectiveness over efficiency when designing the interface)

**Detailed review**:

The paper improves on the traditional Pivot Table approach and lays out an innovative approach to express data visually. In Polaris, users can drag-and-drop fields from schema onto shelves and explore the large multi-dimensional relational database. The product has a promising future, but more user and performance research need to be conducted.

Also, during my research process, I found out Tableau is actually evolved from Polaris. From the publishing of the paper in 2002 to $15.7 deal Salesforce offered to acquire Tableau in 2019, it's amazing to see how an academic data viz paper has transformed into one of the best commercial analytics platforms. 

**What criteria make a VizQL good?** (consider multi-level task typology)

VizQL helps facilitate three important goals that underlie Polaris's design principles: expressiveness, incremental construction, and alternatives. As a declarative language, VizQL allows users to describe "what" picture should be created, but not necessarily "how" to create it. Therefore, any users without prior knowledge of query languages can use Polaris to explore their data.


## awy2108: Alex Yao
Polaris investigates an extension to the pivot table concept to develop dense graphical displays for multidimensional databases. They hypothesize that their categorization of data into specific categories combined with an interface algebra can effectively visualize a sufficient set of queries to make their system useful in commercial applications. 

Strong points:
1. Clearly specifies demands of system in the overview section before addressing system design (Data-dense displays, multiple display types, exploratory interface)
2. Presentation of the system paints a clear picture of the design. The sections start from Table Algebra and progress to possible chart types/categories and finally generating database SQL queries.

Areas for improvement:
1. Would like to see a more comprehensive experiments section on the paper. They only list two sample scenarios. However, as we saw using Tableau in HW1, the system clearly has a large target audience and effective use case.
2. The brushing application specified actually seems like an interesting use case of lineage that could be quite computationally expensive. It would have been nice to see more explanation on this feature.

Review

Polaris sets out to 1) display many dimensions of data simultaneously, 2) generate multiple different display types, and 3) quickly change displays. Polaris meets these goals by quickly and automatically generating table based displays. Each table based display has column and row dimensions, and each entry is a generated graphic.

The first step Polaris needs is a table configuration. They introduce an algebra defining a closed set of operators and operands. The operands in this case are the fields, which are further divided into ordinal and quantitative fields. Each operand is represented by a set. The three operators introduced are concatenation (set union), cross (Cartesian product of set elements), and nest. Nest is a Cartesian product with an additional filter operation for the pairs that actually exist in the table. Using these configurations for the axes, individual panes are formed containing some filtered sets of data. Polaris specifies graph types based on the types of these data (ordinal-ordinal, ordinal-quantitative, quantitative-quantitative). Polaris additionally manages the generation of SQL queries at each of these stages, from selecting the data to splitting the data into panes to the aggregate queries needed to generate the plots.

One of the key strengths of this paper is that it is a complete and implemented system. The theory presented in the algebra provides strong theoretical foundations, but importantly there is a working prototype which is used to generate a large number of figures shown throughout the paper. While the evaluation is mostly hypothetical, it would not be difficult for them to test their system on real users.

Vis Languages

Query visualization languages exist to abstract away the underlying details of querying a database, often by non-technical users. A good language should encompass the functionality of the “how” section in the MTT but reduce the detail a user needs to implement each type.


## ahd2125: Alan Du

The key idea behind Polaris/VizQL is a well-defined declarative language for
describing statistical plots for pivot tables. This has both a well-defined
semantics for specifying queries of multi-dimensional datas (the table algebra
to produce "generalized pivot tables") and a set of options for plotting the
entries of the pivot table. The authors argue that this interface is uniquely
good for exploratory data analysis of high-dimensional data.

Strengths:
- The table algebra was quite elegant in being able to define a very common set
  of filtering operations that you'd want to do with multi-dimensional data (I
  especially appreciated the "nest" operator which I think is really the
  non-obvious one).
- 

Weaknesses:
- I found the evaluation a little unconvincing -- the authors demonstrated 2
  sample scenarios of interactions that you *could* express using this
  abstraction (demonstrating the some amount of expressivity of the
  system), but I don't think they properly demonstrated that this system
  actually helped people explore multi-dimensional data. I think some
  kind of experience report from real-world users would've been really
  great here (or at least a lab experiment of how the system does for
  some artificial tasks).
- This might be an aesthetic judgement, but I I think the system would
  be stronger if it separated out (1) the query DSL/language/library,
  (2) the visualization specification, and (3) the GUI +
  selection/interaction interface. That way, each component could be
  extended separately in future work (e.g. you could add user-defined
  functions in the query language, or custom visualizations in the
  plotting component). As it is, some of the features don't seem fully
  general (e.g. users can define "ad-hoc groups", where
  arguably this is just a type of user-defined function) and it's not
  clear how to implement all of them (e.g. thye mention their tool
  supports "brushing" to select a subset of points that are cross-linked
  across plots, but how does this actually work? Do they just store the
  row IDs of the selected points or something?).

#### Detailed Summary/Analysis

Polaris / VizQL focuses on a subset of visualization tasks: the analysis
of dense relational data with many columns (fields). For this type of
data, they argue that a "table" of plots is the a good way of
visualizing this data. FWIW, I found the physical analogies of tables,
shelves, panes, and layers to be confusing, but as I understand it a
layer is a 2D array of plots, where each row / column of the large plot
corresponds to a different variable that you filter on. Different layers
correspond to different variables that you want to plot within each
(row, col) cell.

The paper didn't really justify the table-interface (other than to cite
Trellis displays and scatterplot matrices as existing interface), but it
does seem self-evident to me that this is a valuable way of structuring
your visualization (although maybe because htis idea of "facet
columns/rows" is deeply embedded in a lot of plotting software I use
today and I'm just used to this way of thinking).

From there, the paper defines a table algebra that let you specify both
the (1) faceting criteria (e.g. which row/column something is in) and
the (2) plotting axis of the subplots. This has four main operaotrs:
concatenation, cross, nest, and dot (although I didn't quite understand
dot -- is this just `nest`, but with a faster implementation? If so, why
can't the system infer the "right" implementation for `nest`?), which
form an algebra in the obvious way. This seems to be a pretty elegant
system, but I did have a couple comments/questions:
- The paper deliberatley mixes the faceting criteria with the plotting
  axis, but I actually think it makes more sense to keep these separate,
  since faceting can only happen with categorical data while plotting
  axes can be quantiative too. I would have done a system where you
  speicfy `row, col, x, y` separately.
- Cross, nest, and dot seem redundant to me (instead of A/B, why can't
  we specify A x B and infer when there's a hierarchy?). Dot also just
  seems to be an "efficient nest implementation", but I don't see why it
  couldn't automatically be inferred.

Implementationally, this compiles down a set of SQL queries (1
query per row/column). This seems like a good "obvious" approach to the
problem, although (1) for some reason they don't do a projections (all
the queries are SELECT *?) and (2) I suspect for some plots you could
probably do a single `GROUP BY (row, col, layer)` query instead (e.g.
for box plots, where you only need summary statistics). The paper admits
that the existing solution has poor performance on large aounts of data
(10s of seconds per query), so clearly this is not the foucs.

The paper also describes a description, but TBH I find the mapping onto
visual elements not super unique (I htink that the `ggplot2` has
probably a better breakdown of how to specify the actual visualization)
and I kind of glossed over this section (I assume Polaris is older than,
say, `ggplot2` or `altair` which are the plotting libraries I'm familiar
with and so it's probably unfair to judge Polaris by my standards now).

The paper also describes the GUI interface (e.g. sorting data, deriving
new data, and selecting data). They did a good job covering a lot of the
common manipulations one might want, although they didn't really explain
how the data selection (brushing + tooltips) were actually implemented
(e.g. do you issue more DB queries on every user interaction or do you
cache them somewhere? Is this why we always do a `SELECT *` for each
(row, col, layer) pair instead of having a projection?)

#### What criteria makes a visualization language good?

I think there are a number of key criteria you could judge such a
language on, but a lot of it would depend on the specific use-case:
- Sufficient expressivity -- the language needs to be able to express
  "enough" different types of plots that users don't feel constricted by
  it. Ideally, the system would be "extendable" and support user-defined
  data transform + plotting functions, but I don't htink that's strictly
  necessary.
- Consistency/composeability -- there should be a clear intenral logic
  to how the language works (otherwise it's not much better than just
  memorizing a bunch of ad-hoc visualization code for each use-case)
- "compileable" -- ideally, the language would be efficiently
  implementable into actual running code, but depending on the system
  this might be more/less necessary.
- Human useability -- I would group in things here like teachability,
  amenability to automation (e.g. automated code formatting,
  typo-tolernace for good error messages), and succinctness.
 