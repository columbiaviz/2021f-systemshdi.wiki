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

## sc4917 : Samuel Coburn
The primary purpose of machine learning interpretability is to disambiguate the processes utilized by a machine learning model to have a better understanding of how it accomplishes specific tasks. 

As shown in the papers, there are many different ways in which we can increase the interpretability of machine learning models. As mentioned in the work of Olah et al., one method of interpreting machine learning is to extract meaning from the hidden layers of the machine learning model. When finding the relationships between aspects of the input data, a machine learning model can find subtle patterns that were not explicit to the developer when creating the model. As such, it is important to be able to interpret the processes of the hidden layers such that we can understand these subtleties. Another method of interpretability is to create a scoring system in which the model's output can be assessed on a standardized set of metrics. In natural language processing, BLEU scores are used to evaluate the efficacy of machine-translated texts (texts are that are translated from one language to another using machine learning). Implementing a scoring method such as BLEU, we can understand whether or not a machine is meeting a standardized set of metrics.

In order to reach the goal of increasing the interpretability of a machine learning model, we can design an aid that allows the user to visualize the model’s abilities throughout its training and testing process in order to learn more about what the machine learning model is doing. Utilizing a language like Python which supports a variety of machine learning libraries like SciKit Learn and Pytorch, the aid can graph the outputs of a model’s hidden layers throughout the learning process. Doing this, the aid will provide a user with a visual representation of the model’s ability to learn over time.   

## hz2653 Hazel Zhu

1. What is/are the most important tasks(s) of ML interpretation?  (Tamara's typology may not be sufficient in this case, so simply describe the tasks)

The task of ML interpretation is to decode the process of machine’s decision making and make it transparent, so as to evaluate the correctness of the model and reduce misuse of ML. 

2. What are the different approaches to "interpreting ML"?

- Modeling using logical conditions: the model by which machine makes predictions based on conditions and a list of rules containing statements involving “and”, “or”, “if-then”, etc. 
- Linear modelling: this model takes the form of a scoring system with integer coefficients. Machine makes predictions based on the scores (assigned by means such as rounding the coefficients of logistic regressions) and the thresholds. 
- Case-based reasoning: Such methods are domain specific. For example,  for computer vision tasks, the model might extract features of the input and learns similarity between parts of images, so that it is able to make predictions based on parts of images of the test data being similar to thee labelled training data. 

3. Following our model of human data interfaces, propose a design to aid ML interpretation.  (recall that our model is oriented around, task, language, interaction, representation, data model)

The task of ML interpretation is to understand how machines make decisions based on the data input. In order to understand the meaning behind machines’ decisions, such meaning can be represented with visualizations that highlights the most important features in the embeddings and the hidden layers, and interactive visualizations that highlights how such important features are generated from one layer to another. A semantic dictionary, as introduced by Olah et al., would also be very helpful in mapping abstract vectors to actual features, so that the users can understand the representations more clearly. 

## cc4651 Chuhui Chen
P1. As neural network models getting popularity nowadays, its hard to tell why a ML model made its decision. Instead giving user a trained model for solely usage sake, explaining model's reason become key for future improvement and debugging. 

P2. 1. We can make a model that doesn't contain "black box". We already have model such as decision tree where we can find logic path from the beginning state to the final state. 
    2. We can also let model outputs the scoring system it used. Through this score system, we can try to understand ML's logic.

P3. For this interface, it must state what domains of task it supports. The interpretability is defined only when the domain is defined. Once user define the domain, interface should provide architecture of the ML model. It shall allow user to click on component of the architecture and see the visualization of component. By visualization, I meant a history of training with corresponding result. We can bin epochs together to make visualization clearer. User should be able to click on a bin of epochs and view the final result like "mixed4a" in "The Building Blocks of Interpretability".

## kg2949: Kevin Gao

The goal of this review is to assess the area in terms of

1. What is/are the most important tasks(s) of ML interpretation?  
   (Tamara's typology may not be sufficient in this case,
    so simply describe the tasks)

I would say that in ML interpretation, the most important task is ‘understanding’, which, broadly speaking when one applies Munzer’s typology, would probably fall under the category of ‘discover’. The main tasks as covered by Rudin appear to be related to justifying the outputs made by ML algorithms (specifically, understanding how these decisions were made), and on a higher level, what impacts and implications does this machine and its decision calculus have on its outputs and real-life impacts?

2. What are the different approaches to "interpreting ML"?

Broadly speaking, Rudin proposes two approaches to ‘interpreting’ ML, the first of which is to build simple models with explanations already built into them (ones which moreorless follow simple linear-combination models). Alternatively, Rudin acknowledges the existence of post-hoc models that take pre-trained ML models and attempt to explanations and feature-importances for various extant ML models (and makes the argument that most if not all post-hoc explanatory models are insufficient for offering acceptable explanation for black-box ML models). There’s various post-hoc models that weren’t covered, but some extant models include SHAP plots, ICE plots, and perturbation testing. 

3. Following our model of human data interfaces, propose a 
   design to aid ML interpretation.  (recall that our
   model is oriented around, task, language, interaction, 
   representation, data model)

I think the most important goal in ML interpretation is understanding ‘which features are most important’, and extrapolating from that, ‘how do features interact when generating an output’. In order to do so, I think the interface should take a trained ML model (and thus, also be able at least by index, to offer channels into each model feature). On a baseline level, I think a bar-chart would show how important each feature is relative to each other (we assume there is a ‘black box’ that can oracle out the relative importance of each feature), as well as ways to highlight/select two features and see how important they are relative to each other (perhaps through color coding or a correlation/importance function). Additionally, it might be worth noting or seeing visualization or results that are possible without the input variables or their result when subject to perturbation testing, which is the outputs when the columns are perturbed to contain nothing but nonsense data. 

 
## sl4922: Su Li

- The most important tasks are to understand what does the model detects(feature visualization of output vectors) and how does the model detects/learns(attribution, semantic dictionary). Since ML relies on the training data(bad data in, bad output comes), the task should also include understand and evaluate the quality of training data, which can be accomplished by using traditional visualization tools.

- Olah et al. mentioned several existing approaches: feature visualization(input and output layer visualization), attribution(answers how a model makes a decision by explaining the relationships between neurons), dimensionality reduction(reduce thousand-dimension vector to low-dimension), semantic dictionary(pair every neuron activation with a visualization of that neuron and sort them by the magnitude of the activation).

- Take understanding how a decision tree predicts as an example. Given an input, users should be able to know which part of the sample data contributed to the result in what way. The representation would be tree-like. The language would be the underlying language that used to implement the decision tree(python, js, etc.) and sql. Interactions include filter, selecting and modifying(normalize) on the sampled data to generate a new tree and changing the input resulting in a new path and output. 


## sc4294: Shelly Cheng

The goal of this review is to assess the area in terms of

1. What is/are the most important tasks(s) of ML interpretation? (Tamara's typology may not be sufficient in this case, so simply describe the tasks)

> I think the most important task of ML interpretation is to provide a level of transparency to the public on how algorithms come up with the conclusion, especially in high-stakes decision making, it's essential to ensure fairness and social justice.

2. What are the different approaches to "interpreting ML"?

> Three main approaches mentioned in Rudin's paper is to 1) logical model, 2) scoring system, and 3) domain-specific knowledges

3. Following our model of human data interfaces, propose a design to aid ML interpretation.  (recall that our model is oriented around, task, language, interaction, representation, data model)

> One of the main tasks is for users to be able to reproduce or predict the results if we control the input. Therefore, an area to aid ML algorithms is to help users understand how the models map the features (i.e. input) to the result (i.e. output)

## jat2164: Jeff Tao

1. The high-level task in interpreting ML is for the human to understand *why* a particular output is predicted by a model for a given input in human terms. *What* information is necessary to achieve this understanding varies by model type and domain.
2. The two approaches, broadly, are post-hoc explanation of black-box models, and the production of inherently interpretable models.

   Explanation models are ML models distinct from the actual predictive model that produce output that explains the real model. Crucially, explanation models merely agree with the real model: they do not directly explain them. One type of explanation for the domain of image processing is *saliency maps*, which give some visual feedback on what parts of an input image most affected the output result. Another is counterfactual explanation, which describes what small changes could be made to the input to produce a different result.

   The three types of interpretable models discussed by Rudin are models using logical conditions (if-then), linear modeling (scoring), and case-based reasoning (for domain-specific notions of "reasons").

3. I'll focus on the narrower case of an interface for better understanding the decisions from logical condition models, assuming we already have a trained model and want to better understand its decisions. The language of this system is exactly the input to the model. If examining a single case, the user should be able to adjust the input via direct manipulation. If examining inputs in aggregate, the user should be shown some visualization of each dimension in the input set. Since a decision tree can be encoded as a flowchart, a useful visualization to aid in understanding the decision would be to highlight the paths taken by the input. On an input set, we could encode greater/fewer inputs mapping to a given path as color, giving a heatmap of how inputs flow through the decision tree. As the user varies the single/multiple inputs, the visualization should update accordingly. My hypothesis is that allowing a user to directly manipulate the model input and view the resulting decision path will allow them to develop an intuition of how inputs map to outputs.

## cab2299: Ciaran Beckford

The ML model should be interpretable by human understanding and not require a secondary model to “explain” it. ML interpretation should provide the user with an understanding of “what the network detects and explain [why/]how it develops its understanding”. 

One approach to interpreting ML is to analyze the input layer and the output layer. For computer vision models, the model will consume an image with vectors defining the red, green, blue, and alpha channels, and output a label. These aspects of the model are relatively easy to build interpretations around but they lack explanations of the processing of that picture and how it came to produce that label. Another approach to interpreting ML is to build a model that interprets the original model. This treats the first model as a sort of “black-box” which in and of itself is unintelligible and requires a second model to interpret it. However, the problem with this approach is that it creates an unnecessary model and the explanations may not be 100% accurate which makes the user cast doubts towards the original model. Rudin argues that models and their input data should be constructed to be interpretable which would remove the requirement for a second model to explain the first model. This approach can be seen in Olah et al.’s work “The Building Blocks of Interpretability”. Their model from a CV perspective uses grouped neuron activation and layer attribution as well as a “semantic dictionary” to create a model that allows the user to generate interpretations of how the model came to label an image dataset. 

ML interpretation is seemingly domain-specific, so human data interfaces to aid ML interpretations are likely to be domain-specific as well. I propose an interface for understanding Automatic Speech Recognition (ASR) model decisions. A time-delay neural network (TDNN) — a type of feed-forward neural network — considers context before and after a timestep t. The interface will consume a speech audio file and the underlying model outputs segmented words. The interface will display the highlighted tree-like graph of connected neurons for poignant time steps and generate a spectrogram for that time context — highlighting regions of interest on the graph which can help the user understand what happened at that time step.  

## by2297: Ben Yang

The most important task of ML interpretation is being able to see why an ML model classifies something. If we reduce everything, then the ML model is just technically moving arounds 1s and 0s, multiplying matricies, and applying gradient functions to make the classification or judgment. However, we wish to visualize these weights in a way that is understandable to humans.

We can either build explainable ML models or interpretable ML models. Explainable models are not preferred, as discussed in the second paper. The first paper / website discusses current approahces to building good visualizations for ML systems. The first paper lists the following ways to approach interpreting ML: making sense of how the hidden layers work, visualizing the images that ML models make, creating saliency maps, allowing channel attribution to spatial positions, making things human scalable, and more, depending on layers, atoms, content, and presentation.
   
One model design to aid interpretation would be an attachment of a visualization system to a code editor for ML models. For example, based on if you're using keras, sci-kit learn, or some other Python program, the visualization system will spin up a task based on how your code looked before, and what it looks now, train the model on the dataset you're currently using, and then spin up a visualization. Note that this would only work for computer vision tasks. In particular, this human data interface can be based off of how Lux works in the code editor / jupyet notebook exactly, just for ML systems.

## awy2108: Alex Yao

1. ML interpretation, in the definition used by the first reading, is generating visualizations of components of models to understand their behavior over certain inputs. Generally, some tasks where interpretation could be used are model debugging, output explanation, and investigating biases. The input to interpretations is a trained model and some sample input which a user would like to investigate. Then, either as a direct byproduct of the model execution or as an extra analysis step over the execution process, visualizations are generated which describe individual neurons, neuron interactions, or end-to-end computations.
2. There are specific approaches provided in the first reading, and more general tactics mentioned in the second. Rudin also notes a distinction between “explanation” vs. “interpretability,” where explanations are models fitted after the initial training to provide explanations about the behavior of a specific model. In this sense, the models from the first reading are explanations:
* Feature visualization - The authors present “semantic dictionaries'' which can interpret activations at the individual neuron level (fine-grained), or at the entire neural network level as a vector. These activations are individually mapped to UI visualizations, taking as input numerical vectors and returning pixels. For fine-grained visualizations, they order the generated visualizations by activation magnitude, indicating higher numbers may be more relevant / telling to a user.
* Attributions - These interpretations describe the relationships between neurons. The authors describe this as the “how” for a neural network. A common example of attribution visualization is saliency maps, which are depicted as heat maps over an original image describing areas of particular importance to the final result. The authors present a version at the individual layer level in the network to determine areas of more importance.
* Dimensionality reduction - Techniques like t-SNE and PCA, useful for visualizing generic vectorized data, are also used to reduce the complexity of images generated in semantic dictionaries and saliency maps.
Interpretations from Rudin are models which naturally encode human understandable content as part of their structure. This could be CV models which actually determine similarity to an existing set of birds, or a generated logical output in the form of if-else statements which a user can go through and execute.
3. Not sure on the actual feasibility of this, but an interesting visualization system could be a recommendation engine to reconcile the first article’s idea of “explanations” with the second paper’s ideas of “interpretations.” A vis system could take as input a trained deep neural network, set of example inputs, and a specification on the explanation grammar defined by the first article (layers, atoms, content, presentation). It could then try and modify the structure of the neural network to adhere to the explanation grammar so that the output presentation is generated as a byproduct of model execution.

## cee2130: Carlos Eguiluz Rosas


1. Suppose I have a model M designed for some domain that outputs some score/classification S based on XYZ attributes from data. The task of ML interpretation are as follows:
    - Best translate the value of S into a human readable form for the person in the domain such that they are able to understand its implications in the greater scheme of things. 
    - Outline the procedures/decisions made by the system at either a fine or high level such that M’s abstraction is better understood by the users impacted by the system. 
    - (Less important) Determine if the subsetted XYZ attributes that optimizes M are the only ones that optimizes / produce such result 

2. The different approaches are listed as follows:
    - Outlining the mode’s abstractions such as the model’s layer(s) and possible pathways/decisions taken by the neuron
    - Creating a another model to explain (not necessarily interpret) the original black box model
    - Modeling with logical conditionals, which consists of statements with logical conditionals
    - Linear Modeling via Scoring Systems
    - Defining interpretability for specific domains and creating methods accordingly

3. Since some models can work best for certain problems, regardless of domain, a possible interface for this scenario would be one that is able to visualize the model’s procedures (e.g. the user can understand how the data flows, what procedures it takes, and what attributes it choose to hone in), add/import domain knowledge for more alignment between the system’s and the user’s domain knowledge, and output readable results that leads the user to no confusion or misinterpretation (e.g. a short objective summary based on its findings and/or imported knowledge). 