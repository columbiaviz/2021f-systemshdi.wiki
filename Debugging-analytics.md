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