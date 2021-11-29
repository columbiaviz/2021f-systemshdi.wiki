### Instructions


```
## YOUR UNI: YOUR NAME

1. Contrast the problems of interpreting ML and query explanations.

2. Describe how query explanation techniques would affect human data interfaces.
   Consider our model of HDI (language, interaction, visual representation, etc)

3. The readings define "goodness" measures for explanations.   Step back
   and assess what characteristics should constitute a good explanation.
   Is there a single goodness measure?

```


# Reviews

## hp2565 Haoran Pu

- 1 I view this question from two perspectives
    - In the sense of the problem scope, both are tackling a causal-inference problem where interpretable is trying to analyze the cause of why ML is effective and trustworthy while query explanation is trying to find the set of data that address the anomaly. Please note that in both cases, the analysis is all numerical analysis (the first can be viewed as a stochastic analysis, and the second one, at least from the paper is to find the most influenced set based on the aggregation function)
    - In the sense of challenges, interpretable ML is sometimes outside the scope of ML because of the monetization of the proprietary algorithm while on the other hand, once data is fixed, query explanation is a complete operation.

- 2 It won't affect too much on language (from my understanding VizQL is enough). However, this task changes some aspects of interaction and visualization: the user can label and interact with "outliers" and then the language computes and visually encodes the causes. 

- 3.1 Here I assume the input data are the only ones that I could access:
    - 1: Logically sound: the analysis shall be at least deductive in the sense that "if the universe is the data, then the causal statement is valid". And this actually appears in the paper where predicate containment has a strong similarity with a logical consequence in first-order logic.
    - 2: Understanbility: the causal inference shall be at least understandable for usability. If sometimes it is not possible, at least follow the Razor principle where we prefer the one with a smaller logical footprint.
    - 3: Inferential: the explanation is something that is non-obvious or maybe tedious to find

- 3.2 Here the definition is based on the influence (change if the datum is not in the dataset) where I believe there can be other measurements such as the cluster which has the most aggregation measurements. However, please note that this measurement is similar to K-means and hard to optimize.

## sc4917 : Samuel Coburn

The main difference between the problems of interpreting machine learning and query interpretation is what exactly is being explained. In machine learning, the model in question is trained using pre-processed data in order to solve a task. The disambiguation lies within the hidden layers of the model, where the mathematical transformations that reveal information within the provided data occur. In query interpretation, the disambiguation lies within the results of the data itself, rather than the specifics of a process like in machine learning. For example, the paper revolves around a system used to describe the existence of outliers in a dataset.

In order to support query interpretations, human data interfaces would need to add specific interaction methods and visual representations. After performing a query, the interface would have to display some sort of query interpretation to the user (whether that is highlighting specific outliers, trends within the result, or otherwise). The user should be able to interact with said query explanations in such a manner that they can actually gain valuable insight into their query results through their interactions with the interface. For instance, the user could aggregate data with similar explanation tags (like outliers or trends).

The “goodness” of an explanation lies within its ability to accurately provide the relevant information necessary to gain insight into a specific ambiguity. Some of the characteristics that can help measure the “goodness” of an explanation are:

Succinctness: The explanation should be clear and concise in its delivery. The individual receiving the explanation should be able to follow the explanation, and should, ideally, be able to remember it.

Thoroughness: The explanation should provide all the necessary context and information necessary to accurately answer the given question at hand. Thoroughness goes hand-in-hand with succinctness, as it is not feasible to provide all possible information on a subject to the individual requesting an explanation. 

Comprehensibility: The delivery of the explanation should match the user’s ability to understand it. For instance, technical details should be left out of explanations given to novice users; additionally, it might be helpful to give comparisons to concepts they would be familiar with to aid in understanding. 

Because the “goodness” of an explanation can be measured through the aforementioned characteristics (along with others), there is not a singular “goodness” measure. In reality, the “goodness” of an explanation is a balance between the three aforementioned characteristics, and there is not a specific threshold that needs to be met in order to be considered good. The balance of the three characteristics changes on a case-by-case basis. 

## kg2949: Kevin Gao

1. Contrast the problems of interpreting ML and query explanations.

With interpreting ML, the goal is to understand which features are most important to each model, and to construct a human-interpretable explanation for how the result was produced from the model. On the other hand, query explanations appear to be meant to show interesting features or outliers/explanations for abnormal results or patterns seen in the raw data (before being fed into a ML/data algorithm). So Interpreting ML could be seen as a ‘post-hoc’ analysis of potential outliers (and finding explanations), whereas query explanations are a preprocessing stage to help filter out features/data entries that might end up having unexpected effects on the output (trained) data models. 

2. Describe how query explanation techniques would affect human data interfaces.
   Consider our model of HDI (language, interaction, visual representation, etc)

The most immediate feature/impact that query explanation techniques might help would be to help the data user see what features exist within their data, what the spikes are and to assist the user in finding features (and abnormalities) in their data before use. For example, it might be interesting for the user (before building or running any ML algorithms) to see where the percentiles of their data exists, and in what features possibly abnormal patterns are seen- this could save the user a lot of time in debugging and fixing training data. I could imagine this from a user (visualization) perspective in which features of data might be displayed in a graph/scatterplot and features above a certain threshold might be highlighted (as a sort of warning, ‘is this data really expected or the result of an abnormality?). From a language perspective, I could see a system where the user could select a r-value or standard deviation measure beyond which data would be marked as an outlier, or else other ways for the user to denote data as outliers (above a certain threshold, or an adaptive threshold?). The user could then be told which are the values above a certain threshold (or above a given value), with the automatic option of excluding or pruning the data subject to the outlier designation.  


3. The readings define "goodness" measures for explanations.   Step back
   and assess what characteristics should constitute a good explanation.
   Is there a single goodness measure?

I think there isn’t a true single ‘goodness’ measure for characterizing a good explanation, since for each use case the definition of ‘goodness’ might change. I am imagining a situation where for instance, we might care deeply about outlier detection (for example, we might not want obvious outliers in an algorithm that relies heavily on the mean), whereas on the other hand, in a different algorithm or situation, one might not care as much about outliers but wants to look at overall trends (for example, where the median is more heavily used). I think that the characteristics that constitute a ‘good’ explanation might be dependent more on each individual use case, but should overall have the quality that they are relevant to the user and can offer insight for the data/business case that they are using query explanation for. I think overall however, a ‘goodness’ measure should still offer an explanation for the data and how it ended up the way that it is, so whether that is by pointing out outliers or through less aggressive pruning for percentiles or trends in data, it should still have a way to tell the user how much each feature or what parts of each feature might have the most influence on the output. 


## 4651 Chuhui Chen
1. In both cases, we lack the knowledge between the input and outputs. In ML, we know the input and output but we don't know the logic of the mythology/scoring system those "black box" models used to compute the output. In aggregated query, we know the output and input but we have don't know the exact inputs used to generate the intermediate query that is used to compute the output. 
2. When dealing with tasks such as discover and present, being able to explain the appearance of outlier is crucial. When users trying to find a general pattern, the appearance of the outlier should be reasonably justified. Otherwise, it will become a weakness in the statement that undermines the credibility for both users and users' conclusion. Another interesting interaction directly related to query explanation techniques is the "zoom in" function. This function often used to put more attention on the outlier, combine the query explanation with the zoom in interaction seems reasonable to me.
3. I believe a good explanation should address the causality rather than correlation backed by real world fact. However, such real world knowledge are often missing in the system, for example physics laws that explain the outliers in the temperature reading example in the paper are not available for the system. Given this limitation, we may have multiple goodness measure to address the correlation. 


## sc4294: Shelly Cheng

1. Contrast the problems of interpreting ML and query explanations.

The main task of interpreting ML is to understand what features of the data have been used in the "black box" to train the model and help users to better understand the mechanism. However, the main task of query explanations is to help users to understand how some specific data impact the aggregation results.

2. Describe how query explanation techniques would affect human data interfaces. Consider our model of HDI (language, interaction, visual representation, etc)

The tableau's demo of the explaining data feature uses visual representation and interaction. Users interact with ML ranked dimensions on outlier data and use the interface to select or deselect certain types in a specific dimension to explore the data. In the case of Tableau, the feature is built on top of its existing language, VizQL, so no additional language is needed. However, I can also imagine that researchers create a new language to easier explore aggregated query results.


3. The readings define "goodness" measures for explanations. Step back and assess what characteristics should constitute a good explanation. Is there a single goodness measure?

If I have to have a single measure for goodness, I will think that how flexible the system is for users to achieve his or her tasks. It could be trends, outlier detections, data removal, etc. The explanations have to be insightful to be good, versatile enough for various types of use cases, and of course, easy to use.

## sl4922: Su Li

1. Contrast the problems of interpreting ML and query explanations.

Both interpreting ML and query explanations are trying to understand how does a subset of the input data contribute to the overall result. The difference is that ML debugging focus on overall features while query explanations looks for outliners and their effects on the query result. (scorpion looks for influential predicates)

2. Describe how query explanation techniques would affect human data interfaces. Consider our model of HDI (language, interaction, visual representation, etc)

   The implementation varies. To implement it in the existing visualization tools like tableau(Explain Data), the visual representation wouldn't change much. Instead, the query explanation should be triggered as an interaction. (Eg. user clicking on an outliner in the visualization). The language will depends on the underlying algorithm that used and the language used to implement the algorithm. To implement it as a tool itself(like scorpion), the language will still varies. However, the interaction will be the user specify sql like queries as the input(including error vector and hold-out result as well).


3. The readings define "goodness" measures for explanations.   Step back and assess what characteristics should constitute a good explanation. Is there a single goodness measure?

   - Wu et al. defines a good explanation as a predicate that when applied to the input data set, will cause the outliers to look normal, while having minimal effect on the points that the user indicates are normal. In this case, we are looking at explanation for outliners. depending on the use case(task), the explanation users are seeking could be different: why is the sales going up after a certain date and why is the aggregate result above a certain threshold. These questions cannot be answered by only looking at outliners.
   - A good explanation needs good data to support. Many outliners/trend/patterns cannot be explained because there is not enough data(amount of data as well as amounts of attributes). The ability to determine whether the data is good enough to explain the result is important as well.

## by2297: Ben Yang

Interpreting ML is all about figuring out how an ML model black box is leveraging its weights and features to make its judgment or classification. Query explanations are about finding why some outliers exist in a given dataset and what might be the possible explanations for those outliers. We are looking for general explanations when we try to interpret ML results, and are usually looking for outlier predicates when doing query explanations.

A query explanation technique such as the one presented in the reading would allow users to immediatly see why some outliers exist in a dataset and also easily remove them to get a better analysis of any given view. Ideally, since this outlier removal and explanation is automatic, from the language perspective, there shouldn't need to be a long input to remove the outliers. Furthermore, each outlier can be tagged, and when hovering over the data point, the user can interact with the outlier to see the predicate causing the outlier to exist. Furthermore, users can also determine groups of outliers as well, and possibly even see what the datapoints might look like if the outlier predicates were removed (like with temperature reading). Most of these features would apply directly to scatterplots, but could also apply to other types of charts like timelines and such.

A good explanation, like with a good hypothesis, should fit to and explain all of the existing observations, be succinct (Occam's razor), and should be able to predict new observations. I don't think there should be any other factor that determines a good explanation - if the explanation can be extrapolated indefinitely, then it is true, as long as it is the easiest explanation given. Then, one can quantify the goodness of an explanation by looking at how far away old observations are from the explanation's predictions, as well as how far away new observations are too.

## cee2130: Carlos Eguiluz Rosas

1. From my understanding, both problems differ in what they’re trying to explain (or help the user understand), and why they are trying to be solved.
  - Interpreting ML: Understand how an algorithm, particularly a black box algorithm, derived its predicted output given the inputted set of data attributes, (limited) domain knowledge, and architecture designed by the engineer. The end goal is to “demystify” the algorithm/output so that domain experts, who may not necessarily be data analysts, can understand its mechanics so that it can be appropriately applied within their domain. 
  - Query Explanation: Explain and trace back (if possible) the provenance of a subsetted output, typically outliers, so that one can understand how such a result came to be. The end goal is to provide an accessible entry point for domain experts to obtain some ML-backed explanation for their origin and how it relates/affects the rest of the data. 

2. If query explanation techniques were prevalent in human data interfaces, then, in an ideal scenario, users would be able to select table values (e.g. individual data points from a cross table) or areas within a visualization (e.g. spike in a time-series graph), have the system generate a ML-backed, natural language explanation of their provenance with facts and figures, and allow for the user to recursively continue this process, with one or more views, to either solve some problem or explore the dataset. 

3. My belief for what characteristics constitute a good explanation are as follows: 
  - Humanly readable, preferably using natural language
  - Actionable, meaning I can take action to further my understanding of the (subsetted) data and/or investigate its origin
  - (If applicable) Visually comprehensive such that the figures used to supplement the text are effective at communicating either the contrast between the subsetted data and remaining data, or its origin

Regarding if there is a single goodness measure, I would say no simply because the acceptability and the understanding of an explanation, which both impact the goodness, varies depending on the user. If a domain expert and a non-domain expert were tasked with understanding the origin of an outlier, I would imagine one requiring more information than the other to believe that the cause of such an outlier happened because of XYZ reason. 

## hz2653: Hazel Zhu

1. Contrast the problems of interpreting ML and query explanations.

Interpreting ML focuses on explaining the process of machine learning: for example, how are hidden layers related to different features and how do machines make inferences based on the available datasets. Interpreting query explanations focus on revealing and explaining anomalies in the original dataset. 

2. Describe how query explanation techniques would affect human data interfaces. Consider our model of HDI (language, interaction, visual representation, etc)

Query explanation techniques would help users understand the features of their raw data. Although I don’t think that would affect the language of visualization, I do feel that it is able to change how users interact with data. For example, if users visualize the data with an underlying aggregate query and identify the outliers in the visualization, the query explanation technique would enable to users to trace backwards to find the unaggregated tuples that result in the outlier. Users can possibly interact with the visualization by simply clicking on the the outlier on the visualization, and the unaggregated tuples that are related to the outlier can be shown. Users can then choose how they want to deal with these tuples, possibly cleaning them up before further tasks or investigate deeper into them to understand sources of errors. 

3. The readings define "goodness" measures for explanations.  Step back and assess what characteristics should constitute a good explanation. Is there a single goodness measure?

I don’t think there is a single goodness measure because that would depend on the users’ specific task and the type of user that the explanation is interacting with. For example, a non-technical user might consider an explanation to be good if it is easy to understand, while an experienced technical user might consider an explanation to be good if it’s informative. However, I do think there are some universal good measures. For example, the explanations should not be ambiguous and should avoid extraneousness. 


## cab2299: Ciaran Beckford

Interpretative ML models are models that are constructed in a way to be human-understandable. They are not black boxes where input is consumed and output is generated without knowing what is happening inside. Some computer scientists eschew this model in favor of creating a second model to explain how the first one works. This however differs from the problems of query explanations. The problem of query explanations and interpreting ML is micro versus macro. Interpreting ML is explaining how a whole model works whereas query explanation is explaining specific areas of interest in data. Olah et al. do concern themselves with trying to explain/understand how a computer vision model makes decisions on certain regions of the image, however, Rudin primarily focuses on the whole model itself. Query explanations for applications like outliers are hard because they need to solve problems of backward provenance, predicate generation, and determining which tuples are causing outliers. 

Human data interfaces are built so that users can more easily understand, interact, and analyze data. Query explanation techniques integrated with human data interfaces add another dimension to these tasks. The Berlin Tableau demo of the “Explain Data” feature includes query explanation techniques. Query explanation techniques touch on all three parts of the HDI model: language, interaction, and visual representation. This Tableau feature allows users to isolate a specific point and have the data interface generate a natural language explanation for the outlier, as well as provide some visualizations. Tableau allows the users to even remove/hide that data point from the visualization and show how the visualization changes once it is removed. 

An explanation should use a combination of natural language and data visualization. The use of natural language helps the user understand the general trend/context and the data visualization will help the user drill down further into the point of interest. A good explanation will use context and other sources to generate quality natural language explanations. A bad explanation will confuse the user by being unclear or wrong. There may not be a single “goodness” measure but conducting user studies on the quality of the explanations can help evaluate the goodness of the explanation. 

## jat2164: Jeff Tao

1. The difficulty in interpreting "black-box" ML models is that they do not necessarily map neatly on to semantics that are understandable by humans. Queries, on the other hand, have semantics that are already understandable to some degree: SQL is meant to resemble natural language, and there is a limited set of ways that it can be applied. Whereas the challenge with ML is to understand what the algorithm itself is "doing", the challenge with queries is to understand which inputs produced a certain output, holding the algorithm itself fixed.
2. Query explanation seems like a step towards the "assistant" goal mentioned in Show Me (though in Show Me it was in the context of creating visual encodings). Query explanation seems like a separate mode of interaction after a certain analysis/visualization has been performed, in which the user would then ask questions about the results that they're seeing. Query explanation might also unlock deeper feedback in cycles of iterative analysis, in which the user selects and transforms data, possibly visualizes it, and can then ask questions about the result. With Scorpion, an interesting interaction would be linked brushing between outlier points and a filtered view of an input table showing both the query predicate and the selected input tuples. Scorpion's separation of a "hold-out set" and "outlier set" also creates interaction possibilities for tuning queries, allowing a user to manipulate certain query parameters but denying any manipulations which affect the hold-out set by more than a certain tolerance.
3. The "goodness" of an explanation is dependent upon the current task the user is performing, the nature of the results, and the mental model that the user currently holds, so it is highly situational. Though Scorpion examines explanations for outliers, there are other query results which merit further explanation (for example, the inverse: "why *aren't* there outliers here? I expected the results in group x to be substantially different from group y"). The user's mental model also plays a role here. As we saw in the Bayesian Cognition paper from Kim et al., users can not be expected to update their beliefs perfectly rationally when viewing query results. Instead, we must take their priors into account: why do they expect a certain result, and how much reason do they have to believe this particular result and explanation?


## yt2448: YY Teng
**1. Contrast the problems of interpreting ML and query explanations.**

ML takes input data and processes it with comlex “black-box” algorithms. The problem of interpreting ML using interpretable models to represent the data processing transformation. Interpreting ML is kind of like interpreting data processing language. 

Query takes input data, per user specification, the input data gets transformed into less granular form by selecting or aggregating. In other words, the original data model was compressed or simplified through this transformation. In order to understand some granular correlationship in the data analysis, some granular data needs to be backtraced to add the details back. Explaining query is about finding the appropriate granular relationship in the data model. Query explanation is constructing a model to capture the input data model. 
 
**2. Describe how query explanation techniques would affect human data interfaces. Consider our model of HDI (language, interaction, visual representation, etc)**

Data Model - relational data model. The focus is on ranking the influence of the attributes within an entity, rather than the relations between entities. 

Language - input dataset and a user defined the outlier data point. The language recursively evaluates other attributes, adding them into predicates if they have an influence on the outlier data. 

Interaction - users interact with the query output by specifying which aggregated data points are considered as outliers or hold outs. The user specification of outliers in turn becomes input points for query explanation.
                     
Visual representation - The interface displays original tuples and partitions of the tuples that are outputted by the algorithm as predicates that influences the outlier data points. 
 
 
**3. The readings define "goodness" measures for explanations.   Step back and assess what characteristics should constitute a good explanation. Is there a single goodness measure?**

In the Scorpion paper, goodness is defined by the completeness of influence. The explanation is good if the system can find the complete combinations of influential predicates that caused the outliner in the output data. There is no single goodness measure. Some might argue that finding all the causal factors is unnecessary and too much info, instead,  the most influential single input tuple is more important than a complete combination of tuples. The definition of “goodness” depends on user goals. 

## awy2108: Alex Yao

1. Interpreting ML fixes the data and examines the structure of the underlying models, while query explanations fix the model and examine the structure of the input data. Further, interpretation of ML usually falls under exploration and justification of normal results, whereas query explanations usually focus on anomalous results. Many of the interpretation techniques we saw last week explore different methods of making layers of neural network models understandable. These involve visualizations of different components to understand what the network “sees” over a given input. On the other hand, query explanations over pure SQL cover simpler structures with known properties such as simple aggregates. It is possible to produce provenance information over the queries and conduct backwards analysis to find exact input data that contributes to results. The lines are more blurred with Query 2.0 and Rain, but the goal remains to diagnose issues in the input dataset that may contribute to an interesting output. 

2. The Explain Data demo from Tableau demonstrates how query explanation techniques can be seamlessly integrated into existing data analysis pipelines. Often in exploratory data analysis, people use different HDI to generate visual representations of their data. This process is what reveals outliers and anomalous behavior. The interaction component can link to an external explanation engine which computes potential explanations for the behavior, or it can link to an internal engine which expresses the explanation in terms of the original query language. For example, Tableau generates a new VisQL representation which exactly encompasses the explanation result generated by the engine, which can be further interacted with just like any other Tableau visualization. An interesting component to consider is the latency of these explanation engines, and whether any of them can actually run in interactive time. Explain Data is displayed as a buffered computation which populates when it returns, but this is not necessarily possible under all dataset sizes.

3. The “goodness” measure for explanations is a primary differentiator between the explanation engines presented in the readings. Common factors that seem necessary for good explanations are 1) extent a complaint or anomaly is addressed, 2) some notion of minimality and generalizability, and 3) interpretability of the explanation. It is clear that removing some identified output result is almost always possible, if not by trivially removing every contributing tuple for that result. However, the side effects of doing so can render an explanation useless. This is maybe similar to the problem of overfitting in machine learning. We want some explanation model which is general in the sense that it explains anomalies in terms of only the unexpected or interesting input data points. 

