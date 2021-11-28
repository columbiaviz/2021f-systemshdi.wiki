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

