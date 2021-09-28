### Instructions


Use the following template and add your review at the bottom of the page.

```
## YOUR UNI: YOUR NAME

This work brings together well-founded ideas in another discipline (psychology)
to visualization.  Why was this paper necessary?  (1-2 sentences)

State the hypotheses and why it matters. (1-3 sentences)

Write a concise summary of the paper, focusing on the novelty wrt 
related work, the core technical idea, and the main implications of 
their findings. (3+ sentences)

Optional: comment on the pace of the class and, if applicable, 
any potential remedies. 

```


# Reviews

## hp2565 Haoran Pu

 - Q1: This paper is necessary for the sense that, data visualization is a special form of cognition problem with a specific technique, which in result may vary from the finding in standard cognition research bayesian. And this paper tries to fit the findings in generic cognition problems into data visualization to see the same and specific.
 - Q2: the paper has at least 3 hypotheses from the three studies:
    - human's cognition does not perfectly rational and so approximate Bayesian inference is a better fit than standard Bayesian inference
    - It is unclear that some parameters in data visualization (such as sample size) are sensitive in the Bayes model.
    - Uncertain data visualization (same visualization with deviation) encourage cognition to resemble from standard Bayesian model

 - Q3: for the 3 studies:
    - 1: for each participant, the authors measure the mode and its corresponding subjective probability, and then applying standard regression technique to minimize the square error. In the end, the paper finds that only 4% of the participant's Bayesian models are close to the normative Bayesian model.
    - 2: the paper performs the same experiment as `1` but uses datasets with sizes under different magnitude (158 vs 75000), and then computes the perceived data size by the semantic meaning of estimated beta distribution (alpha + beta = total). And the result shows two datasets perceived dataset is under the same magnitude, which suggests strong statistical evidence that data size is less sensitive.
    - 3: the paper deployed the technique of assuming data follows binomial distribution (N=n, p=success proportion), and then made a set of visualizations based on the synthesized dataset, where some participants are subject. In the end, the finding shows the uncertain sections perform a normative Bayesian model, in addition to correction of perceived data size.

## sc4917: Samuel Coburn
The paper “A Bayesian Cognition Approach to Improve Data Visualization” begins by describing the historically desirable data consumer as one who abandons their preconceived notions or perceptions and views the data in a vacuum. This paper is essential in the fact that it flips this norm on its head, providing a quantitative method to analyze the cognitive influences during visualization evaluation.

As mentioned before in this review, the paper attempts (and succeeds) to model cognitive influences in visualization evaluation using Bayesian cognitive models. Doing so, the authors can model how individuals’ prior experiences influence data interpretation, how cognitive influences are changed from data visualizations, and how beliefs can change over time.

The novelty of this paper is clear from the very beginning: seemingly for the first time, the authors are attempting to use psychological techniques in order to define and analyze how an individual’s background affects their interpretation of data, rather than assuming every user can perfectly understand data aside from their prior lives. The authors use a Bayesian cognition model in order to quantify and approximate these influences. Not only were the authors able to successfully model human cognition using their Bayesian approach, they were also able to get insight into how humans perceive and understand data; for instance, the results of their work implied that humans do not fully accept data as truth after viewing it.

The only thing that concerns me about the class pace of writing is the deadline for the research project proposal. I have an idea of what type of project I want to conduct, but I am unsure of any topics that would be considered novel within the field. I am finding the proposal a little daunting, especially considering it is due at the end of next week. 