### Instructions

Over the next several weeks, you will practice writing paper reviews similar to
reviews written for research paper submissions.  [The readings list page](https://columbiaviz.github.io/2021f_w6998/papers) 
links to some "how to review" papers.   If in doubt, compare with alternatives/related work.

This review will be for the required **Instrumental Interaction** paper.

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

You've now read today's and the task taxonomy papers.  You have also USED many 
visualizations with different interactions, including Tableau.    
What characterizes interaction in Human Data Interfaces? (1-3 sentences)

```


# Reviews

## sc4917 : Samuel Coburn

For this lecture, we read two research articles on the concept of interaction design. The first, "Instrumental Interaction" by Michel Beaudouin-Lafon, attempted to broaden the scope of graphical interaction by developing a novel interaction model centered around the intermediate elements of a user interface. The second article, "Interactive Dynamics for Visual Analytics" by Heer and Shneiderman, introduced a new taxonomy to describe and analyze visual analysis tools and applications.

The strength (or significance) of Beaudouin-Lafon’s article lies within its introduction of the interaction instrument within his Instrumental Interaction model to describe user interfaces; his description of the interaction instrument class provides a new perspective and more nuance when talking about the individual elements within a graphical interface; for instance, the menus and scrolling bars are given as examples within the article as instruments that allow the user to access additional commands or view different information on screen respectively. 

Heer and Schneiderman’s article’s significance comes from the high-level overview of the fundamental aspects for visualization tools from a user’s perspective; the list of functions that they provide are clearly organized into three categories that encompass the methods in which users interact with visualization tools. 

Beaudoin-Lafon’s Instrumental Interaction model falls short in comparison to its analysis of WIMP interfaces. Having read Matthew Brehmer and Tamara Munzer’s "A Multi-Level Typology of Abstract Visualization Tasks", the novelty of Heer and Schneiderman’s article was not obvious, as it seemed to be the natural extension of the taxonomy introduced in Brehmer and Munzer’s paper (from my albeit limited perspective).

Beaudouin-Lafon begins his article by describing and analyzing (at the time) current user interface technology. When analyzing the WIMP interface according to Schneiderman’s principles of direct manipulation, Beaudouin-Lafon states that the interface does not hold up to scrutiny. He states “accessibility is hindered by the growing number of interface objects that are not objects of interest” (Beaudouin-Lafon, 2). When describing his Instrumental Interaction model, he bypasses Schneiderman’s principle by arguing that interaction instruments become objects of interest in and of themselves. In comparison to his criticism, the classification of interaction instruments as objects of interest does little to address the initial point of accessibility. Despite this shortcoming, the Instrumental Interaction model’s purpose is to provide a vocabulary to describe the virtual tools through which users interact with an interface with a deeper level of nuance and understanding. 

Heer and Schneiderman give a high-level overview of the aspects that contribute to well designed data visualization tools throughout the entirety of their article. The article classifies the specific tasks and methods of data visualization tools into three larger categories: data and view specification, view manipulation, and process and provenance. For each of the categories, Heer and Schneiderman give insight into the necessary methods of these tools. For instance, one method described is the ability to filter data in a visualization, a functionality within the data and view specification category. As mentioned earlier, the article fails to distinguish itself from Brehmer and Munzer’s article. Although their article did not relate their described taxonomy to the realm of interaction and interface design for visual analytical tools, the overall foundation is seemingly present, and this article seemingly translates it to their niche.

Reading these articles and using data visualization tools and interfaces myself, I believe interaction in human data interfaces should be defined by the ability to intuitively encode, filter, and present data. 

## Haoran Pu: hp2565

 - Question 1
    - For the first paper, the authors identify the situation where HDI designers have a preference for sticking to a small set of techniques, while the existing models can be improved in terms of expressiveness. Based on the situation, they address it by introducing a novel interaction model via defining the core properties of the core instruments and users actions so that the new model is both 1) can be easily extended from the traditional approach and 2) enhance the expressiveness as well as a metrics of quantitative measurements for cross-comparison.
    - For the second paper, the authors recognize that during data visualization developing cycles, the effectiveness of interactive tools is hard to analyze without proper standardization, which leads to a solution of introducing a set of taxonomy to describe the diversity of data interaction for assisting the designers during development.

 - Question 2: Strong Points
    - Paper 1: The recognition of `Degree of indirection`, `Degree of integration`, and `Degree of compatibility` are quite interesting, as such quantitative measurement of the interaction system can provide a meta-analysis about `what makes an effective/ineffective interaction system given a domain` by examining the distribution of the measurement across different tools, which can be validified if there is an observation of a consistent pattern.
    - Paper 2: When I compare this paper with the Polaris paper, one strong point that comes to my mind is its examples of demonstration: it has examples across different data types (both relation and un-relational such as matrix or text graph), which gives me a strong sense that this categorization is indeed expressive enough for various types of visualization.

 - Question 3: Weak Points
   - One of the key selling points is expressiveness while I believe the user study case (text editor) might not be supportive: this is not a complicated domain of tasks and interaction, and so not difficult enough to demonstrate the model's expressiveness. A complicated case (such as 3D creation) might be more helpful for readers to understand how this novel model works on a complex system.
   - If we categorize this paper by task taxonomy, it mainly focuses on the what (what is the technique) and how (example of the implementation of the interaction). However, as a designer, I also want to see why to use a visualization technique against another, given there are plenty of choices already.

 - Question 4: It is quite interesting that the first paper is so generic (Any human-computer interaction) that the model also fits for data visualization. My intuition/hypothesis is the there might be something consistent for effective data visualizations once we analyze based on the model and corresponding quantitative measurements.

- Question 5: I would say at least HDI can be expressed by the following property (however the last one is a little tricky, as we are missing the measurement)
    - Expressive: when a user is intended to perform an action, there exists an approach for the interface to do so.
    - Definitive: when a user is performing an action, the interface shall generate the expecting result.
    - Generic: the interface shall fit users under the assumption that they have a wild range and scope of related expertise.
    - Intuitive: For a pipeline of actions, the interface shall be designed so that the overall effort is low. (E.g. allocate the most frequent and most used action to the area with low effort or using an oracle machine to predict user's desired output, or simple error-checking redo-undo operations)
## cc4651 : Chuhui Chen
Q1. In the first paper, Authors introduce 3 measurements: degree of indirection, degree of integration, and degree compatibility that can be used to analyze instruments. Each instrument is composed of a physical part, the input device,and a logical part. By tuning the measurements, the instrument can be improved. In the second paper, authors introduced a taxonomy that helps users to evaluate the visualization product.  They listed various features with descriptions of the visualization tool.

Q2.   1.In the first paper, authors not only use their measurements to analyze the existing instruments but also how an example which uses their measurements to improve current instruments makes their argument more sound.
      2. In the second paper, the author uses a lot of images to show the implementation of each part of their system. This demonstrates  the system clearer  to the audience than plain text since the readers can see the actual visualization.

Q3. 1.The Authors’ claim, “users can manipulate only a few of them at the same time, usually only one,because of the limited number of input devices”, fails to take user’s capability  into consideration. More input devices doesn’t mean the user can handle it. That’s why now most cars sold in the U.S. nowadays are automatic transmission instead of the manual one.
     2. The measurements authors introduced are very abstract that limited their usage. It is also hard to tell that improvement is caused by changing 
 in the measurement or the implementations themselves. 

Q4.  In the first paper, Authors introduce 3 measurements: degree of indirection, degree of integration, and degree compatibility for analyzing instruments with examples of analyzing existing instruments as well as examples of using such measurements to improve existing instruments.This model is descriptive, where every instrument can be analyzed within the measurements. Comparative, where we can compare each measurement for different instruments. And generative where we can tune the measurement to improve the instrument. The plenty of examples already show the common usage of such models. Yet,  One question in mind remains unanswered. How to use those measurements to tune an instrument? Using such abstract measurements is not an easy task. There are plenty of ways to reduce/increase spatial offset and temporal offset. Not all outputs may be desired. As authors state, as development of this model gets deeper, there might be sub-measurements derived from current measurements to deal with this issue.
	The measurements suggested by the second paper are much more representational compared to the first one. Authors use 19 figures to show the practicality of their model. Those real life examples are quite persuasive, but also makes the paper looks like a great leaflet for users to read in order to make a fine comparison among existing visualization products. From a designer perspective, the guidance it provides is very limited since the there are product existed already, leave limit room for improvement.

Q5. There are two components for the human data interface:
1) interaction between user and data. Users need to be able to process data like writing query or drag wanted attributes to the panel. Performance and usability are the key aspects. We want to generate the desired table in a reasonable time later to be demonstrated. 
2) interaction between user and views.  Users should easily adjust the views, like zoom in or select a desired range to display. 


