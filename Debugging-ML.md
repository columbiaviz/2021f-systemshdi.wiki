### Instructions


```
## YOUR UNI: YOUR NAME

The goal of this review is to assess the area in terms of

1. What is/are the most important tasks(s) of ML interpretation?  
   (Tamara's typology may not be sufficient in this case,
    so simply describe the tasks)
2. What are the different approaches to "interpreting ML"?
3. Following our model of human data interfaces, propose a 
   design to aid ML interpretation.  (recall that our
   model is oriented around, task, language, interaction, 
   representation, data model)
  
```


# Reviews

## hp2565 Haoran Pu

- To the core, the ML interpretation task is to view ML as a causal inference system where we need to know the cause of why input is evaluated in a specific manner. (e.g if ResNet classifies an image as a dog image, what is its reasoning)

- Generically, there are two types of interpretation
    - 1: network-wise interpretation, how activation weight in hidden layer works given an input. Some of the successful demonstrations is the heatmap of the CNN layer (the heatmap generally represents some spatial geometrics such as edges, patterns, etc) or attention alignment of the attention module. (in the example of English-French example, the reverse alignment of some grammar tokens resembles the mapping between English grammar tree decomposition and French grammar tree decomposition)
    - 2: embedding interpretation: ML can generally be viewed as an encoder(feature-extraction) and decoder (inference) composition, this technique is to collect the intermediate embedding and see the clustering effect. (e.g. for image classification, the output of the second-last layer shall cluster images based on the category if successful under some lower dimension projection)

- The language is some ML packages (TensorFlow, PyTorch, etc). The setup input of the interface is a model, some testing data, and trained weights. Then for the users' tasks, they can see the visualization of the ML structure, and see the integrability by the two types: for the first, the user can select a specific map after feeding testing data to see the heatmap/weight scores. And for the second, the user can brush any excess layers, and then the system can perform a lower-dimensional projection (such as SVD) to visualize the clustering effect on the embeddings.

## zl2891: Charlotte Li
Q1. The important task of ML interpretation is to be able to explain the decisions made by a system. This explanation has to be accurate to establish the confidence in using such a system and it has to be presented in the amount of information that can be processed by humans without losing the accuracy. 

Q2. Different approaches to interpreting ML that were mentioned in Rudin’s paper include the following:
- Building “explanation” models for black box machine learning models. This approach basically aims to build a simplified system that mimics the behavior of systems that are too complex and recursive for humans to understand. 
- Building interpretable machine learning models, which entails a few different approaches as well:
   - One approach is to construct a logical model, which is a list of domain specific rules. These rules are more interpretable because they have direct semantics, and it is clear to see what rules a particular prediction suffices to reason about the particular outcome. 
   - Another approach is a scoring system that can be translated to a linear model with integer coefficients. Again because the point score system contains semantics for each of the points added, it is easy to reason about predictions. 
   - Last approach is to define domain specific models based on expertises, an example of this approach would be the article on Building Blocks of Interpretability. It utilizes feature and information visualization of spatial and channel attributions to reason the decisions made in the hidden layers of a training model. It presents the model interpretation in a way humans would look at images and make cognitive decisions about them.

Q3. The data in the case of ML interpretation would be ML models which is basically a set of decisions, and the task in this case is to extract meaning from this set of decisions. I think a language that maps the decisions made in the ML model to a set of visual representations might help with the discovery of the mental model that lies in the model. Moreover, I think interactions that allow users to change different features and parameters of the model which consequently can be shown on the visualization of the mental model can aid with ML interpretation as well. 
