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