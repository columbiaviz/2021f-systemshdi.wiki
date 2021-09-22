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

## kg2949: Kevin Gao

State the hypothesis, and technical contributions:

The technical contribution for the first paper (Beaudoin-Lafon) offers is the Instrumental Interaction model, an extension of the WIMP interface interaction models.  

The technical contribution that the second paper offers (Heer et al) is a taxonomy of tasks that can be used to categorize actions and tasks in visual analysis. 

State two strong points:

1. The Instrumental Interaction model is able to account for the (at the time) standard WIMP models while setting up a framework that encapsulates future human interaction possibilities, such as augmented reality and gesture-based controls (which were not widely used and were highly experimental at the time of writing). 
2. I found the strongest arguments in Heer’s paper to be in the organization of the taxonomy and the fact that he used examples to illustrate real-life uses for each aspect of his taxonomy. 

State 2 weak points:

1. The instrumental interaction model claims to be able to account for new advancements in interactable objects (specifically, that it could potentially be applied to augmented-reality systems). However, the explanation of how the instrumental interaction model could be applied into an AR system is lacking, the author only states ‘the domain objects in addition to the components, have a strong physical component’. This argument could be greatly strengthened if the author were to apply a similar analysis of how augmented-reality data systems and their unique components fit within the instrumental interaction model, similar to their analysis of ToolGlasses in the preceding paragraph. 
2. One weakness of the Heer paper lies in its emphasis on the current industry standard of static visualizations. The typology framework as listed emphasizes data analysis of constant data to make fixed visualizations, whereas in the modern day and age one might want to view varied data across multiple dimensions (for example, visualizing how changing a hyperparameter in a neural network might affect its loss functions and other 2-d metrics). While the visualizations discussed in the Heer taxonomy are sufficient for static analysis, he doesn’t go very far into how such a model could be adapted for dynamic visualizations or analysis. 

Detailed review: go into more detail about the ideas, techniques,
strengths, weaknesses, and areas of improvement

Beaudoin-Lafon’s paper presents a unique view into the state of data visualization at the unique moment in time that it was written (circa ~2000). I believe the historical context is that ~2000 (the same time this paper was written) was during the dot-com boom and the proliferation of computers into both the business and home life. As computers and the internet became more accessible to consumers, there was a movement towards democratizing technology such that it could be used with a lower learning curve, products that we take for granted today (such as Google sheets and Excel) were far less mature than they are today. It’s through this historical context that we must analyze the paper and the suggestions it makes for post-WIMP (Windows-Icons-Menus-Pointing) human-data interactions. I personally found it very interesting that they singled out augmented reality as a frontier of new modalities of data interaction (I believe that at the time augmented reality systems literally weighed 100 pounds and had to be carried as a backpack), in addition to what were new (but to us are now everyday) modalities of interaction, such as mouse-wheels and trackpads. I consider it a strength that the paper considers how their model might be applied towards a system (augmented reality data analysis) that is still not commonplace today. It’s notable that it was intended to be as forward thinking and expansive as possible. However, in what I feel was the biggest weakness of the paper (although this view may purely be a result of my own experience having grown up in a era ten years after the publication of this paper), I feel like the paper might be too strict in its reading of WIMP in that it only looks at opening a window-clicking an icon- using a window and pointing out the action (in that specific order). It’s only natural today that we could resize graphs by dragging along the corner, scroll pages of text or data by using a mousewheel, or else use some other forms of movement. I feel like those existed and may have been in common use at the time but were ignored for a strict reading of WIMP interaction. Perhaps there could be an analysis of ‘WIMP-Plus’ where interfaces that supported some of these taken-for-granted features (such as scrolling) might have been accounted for and the analysis taken into more experimental forms of data analysis, such as a deeper dive into augmented reality or other modalities. However, I also accept that such fields may not have even been germinated at the time and would not have been possible or considered given the technology in its historical context.  



You've now read today's and the task taxonomy papers.  You have also USED many 
visualizations with different interactions, including Tableau.    
What characterizes interaction in Human Data Interfaces?

I believe interaction with human-data interfaces is characterized as a sort of dialogue between the human trying to accomplish a goal in the data interface. The dialogue can be short (imagine pulling up Excel to check a value), akin to asking another individual the time of day, or it could be more involved, such as a deep dive into the dataset with summary measures and statistics. In that each data system offers an interface with the user (a ‘language’) and the user attempts to communicate with and accomplish a goal in a data interaction system, human-data interactions are nothing less than conversations using a mediating language to exchange information and accomplish goals. 


## by2297: Ben Yang

There were two papers for today's review. The first paper by Beaudouin-Lafon presents a new type of interaction model called Instrumental Interaction that covers not only WIMP interfaces, but also new interfaces (such as AR interaction styles). The second paper by Heer describes a new taxonomy for interaction tasks in visualization and lists a bunch of verbs along with associated examples.

The paper by Beaudouin-Lafon was able to aptly analyze new interaction styles such as AR and zoomable interfaces given how old the paper is (it was published in 2000), while also catering to the standard WIMP GUI. The paper by Heer has a good writing style, going into every verb listed and providing multiple examples as well as clear pictures for demonstrating each verb in action.

The paper by Beaudouin-Lafon, in my opinion, seems to over exaggerate the negative aspects of the WIMP interface - for example, it seems like the author equates using modifier keys to typing full commands on a keyboard, which technically makes sense, but ignores the fact that it is still much easier to click on a button than to remember a sequence of keywords and type those out. The paper by Heer seems to have some overlap with the listed verbs: for example, for view manipulation, the verbs select and navigate are quite similar since there doesn't to seem a difference between highlighting something and examining something (i.e., shouldn't navigating imply selecting).

Overall, the interaction model framework in the first paper had a solid idea. It described a good framework for analyzing interaction design in terms of indirection, integration, and compatibility. The sections where the author went through how each of these aspects can be analyzed in current interaction styles was written clearly and made sense. However, the sections where the author discusses both how the WIMP GUI violates some usability heuristics and the main claim that the framework can produce new, quality interaction design seems a bit unconvincing. First, as described above, the author seems to exaggerate the drawbacks of the WIMP GUI, overfocusing on specific nitpicks or making false analogies between WIMP and typing away at a command line. Second, while the last section of the paper shows an example of a search-replace function being produced, I felt like anyone could have come up with the given GUI, even without the use of the presented interaction framework. It seems like the presented interaction model's benefits are being overstated - they are helpful but not key to creating good design patterns.

The taxonomy paper was very well written and had many good examples. The paper was broken nicely into an introduction and then a list of all the verbs described in the taxonomy, with each single verb having three or more examples and pictures describing how and also why a verb is necessary to make a taxonomy that covers all interactions. As for the main weakness of the paper, I thought that some of the verbs could have been combined together - perhaps the author wanted to have exactly four types of verbs in each of the three overall categories to make the paper more neat. For example, there doesn't seem to be a big difference between selecting data and navigating data, since navigating data implies that you're already selecting data, even by the definitions that the paper presents.

I feel that good interactions with HDIs are characterized by manipulating the visualizations through gestures that are representative of common human hand gestures. Similar to how we find smartphone touch gestures to be fast and efficient, visualizations platforms that contain the same types of easy-to-understand hand gestures are overall better than other platforms.

## sl4922: Su Li

1. Beaudouin-Lafon proves that the existing principles cannot be used to evaluate new applications and to fill in the gap, he presents Instrumental Interaction, an interaction Model which can fit in both existing and new applications, provide metrics for comparing alternative designs and facilitate creation of new interaction techniques. Beaudouin-Lafon defined interaction instrument as the intermediate between user and object of interest and then proposed several attributes of interaction instrument. These attributes are used to evaluate the effectiveness of interaction instrument.

2. two strong points:
* Beaudouin-Lafon deliberately uses Shneiderman's principles of direct manipulation to evaluate WIMP interfaces the Post-WIMP interaction techniques. By doing so, he proves that the existing principles (in this case, principles of direct manipulation) is no longer effective to newer applications since 1. objects of interest are not always present because they might be objects of different classes. (eg. Word's style) 2. Command line and WIMP interfaces are complex instead of physical actions. 3.  Interactions are not incremental. (user need to click on dialog box before seeing the result) 4. shortcuts cannot be learned fast. 

* Beaudouin-Lafon further explains the attributes of Instrumental Interaction model by analyzing WIMP interface and Post-WIMP interaction techniques. These analysis helps the reader comprehend the attributes.

3. two weak points

* In related work section, style guides, surface interaction and direct combination are listed without explaining how and why are they related to Instrumental Interaction. It would be better if the similarities/differences among them are discussed briefly after their introduction.

* The table 2 is not straight forward in displaying the comparison of interaction techniques. The degrees of indirection, integration and compatibility can be expressed in numeric number and would be more direct.

4. The subsections under Instrumental Interaction section are not working together to support Instrumental Interaction. In Domain objects subsection, the whole subsection is talking about how different things like material and styles can be domain objects in their respective interfaces, without any sentence relating the conclusion to Instrumental Interaction. Meanwhile, reification and Meta-instruments subsection mentions that instrumental interaction introduces a second type of reification.
To tie subsections together, here's several approaches:
 * brief summary of them before the beginning of subsections, so that the readers understand the purpose of these subsections.
 * more informative subtitles, along with the first sentences explaining how it linked to Instrumental Interaction.

5. To analyze it by the layers we discussed in class along with Beaudouin-Lafon's properties of instruments:
 * Interactions on the data layer are direct. In expressive examples like Vega-like, you can switch data source directly by changing the url. In examples like Tableau, you can add/remove field by drag and drop.

 * Interactions on the layout layer are of high degree of freedom. Through different interactions(code, dialog-box, select from dropdown, select in a span),every attribute of the layout can be modified.


In the meantime, since interactions chain visualizations together(change the filter on existing visualization can let to a new visualization) and visualization is a product of task(regardless of high or low level), interactions chains tasks together for a higher level task/purpose/why. Therefore, all interaction should not diverge from the high-level goal. For example, if the high level goal is to identify a patten, then the available interactions should not include "Share views and annotations to enable collaboration". 

## cab2299: Ciaran Beckford

Beaudouin-Lafon in Instrumental Interaction: An Interaction Model for
Designing Post-WIMP User Interfaces hypothesizes that the extant models of human-computer interaction like WIMP can be improved. The author creates the “Instrumental Interaction” model that seeks to be “descriptive” by including existing and future applications, “comparative”, by creating evaluation metrics against other HCI models, and “generative”, allowing space for new HCI techniques to arise. The author applies the model in the creation of a text search and replacement instrument. 


State two strong points.  (1 sentence each) 

1. The author used analogous language to describe the model’s concept of “direct manipulation” by comparing it to humans interacting with the physical world through the use of tools. 
2. The author explained the concepts “temporal” and “spatial offsets” very well through clear examples such as describing the time it takes to click an “OK” dialog box.

State 2 weak points.  (1 sentence each)
1.  There was a distinct lack of figures showing visual interfaces that were referenced in the text. 
2. The tables of plusses and minuses are relatively arbitrary. 


Beaudouin-Lafon’s model seeks to improve the quality of life that users have in their interactions with computer visual interfaces. This paper is very easy to understand as the author gives very specific and detailed examples that allow the reader to follow along with the explanation of the model. The Instrumental Model defines three criteria for evaluating and comparing extant interaction instruments and the objects they act on: “Indirection”, “Integration”, and “Compatibility”. All three of these criteria are well defined and include easy to understand examples of each criterion, such as the definition of “compatibility” which evaluates the tool on its similarity to a physical tool or action. The author however uses a table of plusses and minuses to score instruments like scrollbars and compare them against the other instruments. The number of plusses and minuses feels relatively subjective and perhaps a degree score (low, medium, high) would be more appropriate. Nevertheless, this figure Table 1 and Table 2, both convey evaluative information in a relatively clear manner. The author devoted a section to analyzing “Post-WIMP Interaction Techniques” giving more credence to the model. The examples of “Graspable interfaces” and “Augmented Reality” highlight the future of computer interfaces under the Instrumental Model. 

Interaction in Human Data Interfaces is characterized by the ability of the user to easily arrange/derive data, manipulate a view of data, and finally share the data. 

## jat2164: Jeff Tao
**Hypothesis & Technical Contributions**

Beaudouin-Lafon seeks to address the slow adoption of post-WIMP interfaces by presenting a new (in 2000) interaction model that generalizes the principles of direct manipulation such that they can be applied to both existing and upcoming interaction techniques. The Instrumental Interaction model consists of domain objects (objects of interest that represent data) and interaction instruments (a mediator of actions between the user and domain objects, separated into physical and logical layers).  Instruments are said to have three properties that can be evaluated: degree of indirection ("distance" in both space and time between the instrument and domain object), degree of integration (DOFs between the physical input method and the instrument), and degree of compatibility (skeuomorphism).

**Two Strong Points**

1. Instrumental Interaction's three "degree" measures are novel, general, and useful. Beaudouin-Lafon successfully applies the Instrument model using these three degrees to analyses of WIMP and post-WIMP interfaces and proves their comparative power.
2. The text search case study is a powerful motivating example for the generative power of the Instrumental Interaction model as it produces an interface that is non-obvious but clearly better than the dialog-based interface that it is replacing.

**Two Weak Points**

1. The definition of an instrument seems a bit confused. Drag & Drop is evaluated as a "generic instrument", but it does not seem to be reified in the same way that the other instruments are as it is not an on-screen object. Instead, drag & drop is more of an interaction property of the domain objects themselves in the same way as clicking on a directory to select it.
2. "Temporal offset" seems underspecified because it depends on interpretations of "action" and "response". One might argue (perhaps a bit unfaithfully) that opening the dialog box constitutes response, as does typing in a search query. The user performs reversible actions (opening/dismissing the dialog, typing and deleting), and modifies an object of interest (the search query) in and incremental and immediately apparent way (letters show up on the screen while typing).

**Detailed Review**

Degrees of indirection, integration, and compatibility are useful lenses for analyzing interfaces, but it is not clear that good interfaces always ought to optimize for them in one direction or another. Scroll bars are described as having a low degree of compatibility due to the mismatch in their direction that the handle moves in and the direction that the document moves in, but scroll direction is something that has caused enough user pain in the intervening decades since this paper was published that it is usually configurable in many desktop environments, or may even be inverted depending on whether the input device is a trackpad or a mouse wheel. Beaudouin-Lafon admits this, writing that "the goal of defining properties of instruments is not to decide which instruments are good and which are bad, but to evaluate them". Despite this, they do seem to be used to criticize WIMP interfaces!

Reification, the process of turning concepts into domain objects, is useful because it allows interface designers to ask what kinds of commands might be common and to create instruments to reify those commands. Meta-instruments, which are instruments that can act upon other reified instruments. The possibilities of meta-instruments seem under-developed, as they are only used in the context of menus and keyboard shortcuts, which are merely ways of *accessing* instruments. Are more powerful meta-instrument abstractions possible?

**What characterizes interaction in Human Data Interfaces?**

Synthesizing aspects of both Heer & Shneiderman and Brehmer & Munzner, as well as my personal experiences, I believe that interaction in HDI is divided into layers depending on whether the user is interacting with the *view* or the *query*:

1. View: the act of viewing a visualization/query result as well as all operations which act upon the *view* but not the *structure of the query*.
    - Zoom, pan, rotate
    - Select (see details, correlate data points in different encodings, highlight/dim)
    - Change encoding
2. Manipulation: actions which change the *query*
    - Aggregate (group by, change granularity)
    - Arrange (sort, filter)
    - Derive
    - Alter data (introduce, delete)
3. Meta: actions on the HDI interface itself
    - Arrange views
    - Annotate
    - Record
    - Share


## hz2653: Hazel Zhu
Q1: hypothesis and technical contributions 

Paper 1: The transition from WIMP to “post-WIMP” graphical interfaces require new interaction models and new development tools. This paper seek to introduce a new interaction model, Instrumental Interaction, to extend the principles of direct manipulation and include new graphical interaction techniques into the model. 

Paper 2:  Effective data visualization requires visual analytic tools with powerful, flexible functionalities and user-friendly interfaces. This paper presents a taxonomy, which breaks down visualization tasks into different categories, to help users and developers evaluate and create visual analytic tools. 


Q2: strong points
1. Beaudouin-Lafon’s paper proposes metrics in evaluating the effectiveness of interface, namely the degree of indirection (spatial & temporal offset), the degree of integration and the degree of compatibility. These metrics attempt to quantify the subjective and qualitative user experiences in interacting with various tools, which provides a possibility for generalization of users’ preferences when there are sufficient empirical data to support its validity. 
2. Heer and Shneiderman’s paper substantiates its analysis with lots of examples from different applications, scenarios and types of graphs, which not only makes their analysis concrete and clear but also adds credibility to the completeness of their analysis. 

Q3: weak points
1. Although Beaudouin-Lafon mentions in the Properties of Instruments section that “a large spatial offset is not necessarily undesirable”, he incorporates the spatial offset into degree of indirection, and suggests that a lower degree of indirection is more desirable when analyzing WIMP and post-WIMP techniques. Although he separates the analysis into spatial and temporal offset, he does not address the spatial offset with sufficient care in his examples to validate why smaller spatial offset is preferred in those cases.
2. Heer and Shneiderman’s paper highlights its contribution in the conclusion section by addressing three groups of people: the newcomers, the developers and the researchers. However, I feel that it can be more specific in terms of how this paper can act as a guideline for them. For example, when it says that “the taxonomy can function as a checklist of items to consider”, it could have been clearer whether the developers should cover the taxonomy as completely as possible or target different audience with different functionalities. 


Q4: After reading the two papers, I feel that I’m slightly confused by the way of evaluating interface in general. It seems that both papers bases their model and taxonomy largely on analyzing existing tools and techniques. For Beaudouin-Lafon’s paper, it uses the fact that “over the past few years, interaction techniques such as inspectors, property boxes, … have become more common in commercial applications” to justify the validity of the interaction model; in Heer and Shneiderman’s paper, they have a thorough list of demonstrations of existing products to show people’s needs and preferences. However, what things are doesn’t necessarily entail what they ought to be. People’s observed needs and preferences may differ drastically when new, ground-breaking interaction techniques come out. Therefore, I’m wondering how much innovation can improvements can be made through empirical analysis that stems from existing products, and how paradigm shift happens in the field of design.

Q5: What characterizes interaction in Human Data Interfaces? 
There are three parties involved in Human Data Interfaces: the user, the data and the audience. HDI can also be divided into two stages: the user interacts with data to produce new data or data visualizations, and this output interacts with the audience. 
For both stages, I believe that are some characteristics that a good mode of interaction has to have:
- Usability: whether the interface is easy to understand and convenient to use
- Expressiveness: whether the interface provides sufficient functionalities for users to manipulate data and fulfill their purpose
- Flexibility: whether the interface accommodates people with varying degree of technical background
- Performance: whether search, queries are executed effectively when instructed by the users and whether visualizations are rendered timely for the audience 

## zl2891: Charlotte Li
Q1. 
This paper proposes an interaction model, which is called Instrumental Interaction, that can be applied in understanding, evaluating, and operationalizing interaction interfaces from the past as well as the recent. It also provides a basis for conceptualizing new interaction interfaces as new hardware technologies emerge.  

Q2.
1. I think the part where reification and meta-instruments is defined for the Instrument Interaction model is successful. In defining Reification, this model not only connects the current typology of interactions with command based systems from the past, but I can also imagine this being a convenient tool for interface developers to conceptualize the implementation of particular tools. At the same time, defining meta-instruments makes the concept of instruments more fluid. 
2. I think the explanation for properties of instruments is very clear with the particular examples given about components of user interfaces that are familiar to the readers of the paper. It is especially effective in explaining degree of indirection with the text-point plot in Figure 2, which plots the relative offsets for different types of instruments. 

Q3.
1. In order to be able to generalize to old techniques of user interface (such as WIMP) and newer hardware developments and technology of user interface (such as AR), the model refrains from giving specific categorizations of both the domain object and interaction instruments. I think having more granularity of the entities in the model would provide more insights on development of UI systems.
2. While the paper gives examples of applying the evaluative part of the model to both WIMP techniques and Post-WIMP techniques, and distinguishes in terms of basic properties of these techniques, it seems that newer systems supported by more diverse hardware is evaluating to similar results, and it benefit from differentiation in them.

Q4. I think this paper does a really good job in devising an interaction model that extends from interaction ideologies from the past and encapsulates newer technologies such as several different interactive visualization systems. From the example shown in the paper about developing a text search instrument, we can see that this system does really well in codifying a more traditional type of user interface on computers. As hardwares for HCI develop, however, a more granular view of the instruments in the system might aid with evaluating newer systems for HCI as well as implementation of new UI systems. 

Q5. I think Figure 1 in the Interaction instrument paper actually characterizes interaction in HDI very well. In words, these characteristics can be
* Input: input in this case can be thought of as the user, specifically pertaining to the WHY part of the task typology, which encapsulates the motivation and definition for a task.
* Medium: medium can be the immediately available actions available to the user in the interaction, such as the HOW part of the task typology paper, where specific actions needs to be done through specific instruments 
* Response: this would encapsulate the output from the computer and the performance of producing such an output that might allow iterations of inputs and outputs. 

## sc4294: Shelly Cheng

**State the hypothesis, and technical contributions**

The paper introduced a new interaction model called Instrumental Interaction, which covers existing interaction styles, including traditional WIMP interfaces, as well as new interaction styles such as two-handed input and augmented reality.

**Two strong points**

1. The model has been used to analyze WIMP interfaces as well as more recent interaction techniques and to design a new interface for searching and replacing text.
2. The model has been used both as a design guide and an evaluation tool to integrate existing interaction techniques and create new ones.

**Two weak points**

1. Lacks analysis on how this model can be helpful for user interface developers
2. Lack analysis on the limit of this model

Detailed review: go into more detail about the ideas, techniques,
strengths, weaknesses, and areas of improvement. (1-2 paragraphs) 

You've now read today's and the task taxonomy papers.  You have also USED many 
visualizations with different interactions, including Tableau.    
What characterizes interaction in Human Data Interfaces? (1-3 sentences)

## tc2963: Tiffeny Chen

Paper proposes that there is a strong need for innovation with interaction techniques among commercial systems due to stagnation associated with familiarity in existing systems. It proposes that Instrumental Interaction will be a significant contribution as it is an improvement from WIMP interfaces in how it achieves its goals highlighting how it encompasses a wider range of graphical interaction techniques. 

State two strong points.  

1. Writing Style – Ensuring that the reader gets an understanding of the higher level context that these interaction models, interfaces [seen in the form of definitions through the paper i.e. WIMP interaction model, interaction instruments] and going further to give analogies and examples before giving a more generalized usage point that applies to the use case of this paper. This is evident in Domain objects: first, giving an analogy of domain objects with text documents before a more generalized definition of domain objects as ‘set of potential objects of interest’ and supplementing this with an example of a 3D modeler. In case, the message is still not clear, they ensure that the ultimate desired takeaway with relation to the paper itself (this occurs primarily in background/related works before the model itself). 
2. Argument was strengthened with its structure of the paper. From past papers, especially with Polaris, there was a greater emphasis on describing the functionality of the new system. As this is more of describing a new interaction model, Instrumental Interaction, there was more space and rationale dedicated in paper to giving context about issues with WIMP interfaces, transitioning into shortcoming they described in introduction related to lack of innovation being incorporated into commercial systems. 

State 2 weak points.  (1 sentence each)

1. Related work doesn’t fulfill the expectation that is described in the summary that there will be a review of related work. The most thorough breakdown of previous literature is in the From WIMP to POST-WIMP Interfaces article with using Shneiderman’s (1983) principles but otherwise the section before doesn’t critically evaluate the different models it brings up but gives brief description 
2. In its criticism of WIMP models based on Shneiderman’s principles, it doesn’t describe why direct manipulation is the gold standard being used to evaluate WIMP. Additionally, it makes claims regarding the issues that users have without necessarily quantifying with user studies. [Perhaps these principles of direct manipulation are the standard of how these interfaces are typically assessed]. 

Detailed review:
This paper grounded its argument in how it compares to existing WIMP interfaces, showcasing the issues with various instruments such as menus and toolbars. The argument up to this point has been well structured in the value add that Instrumental Interaction brings while providing a framework in evaluating against rationale of direct manipulation. However, it’s interesting that this paper serves as such a direct authority in the claims that its making especially for the analysis section as these interactions in terms of quality is evaluating in a more descriptive sense, but in terms of efficacy, this like past articles we’ve seen isn’t necessarily validated against a user base in how for example ‘low degree of interaction’ is affecting usage of scrollbars.

You've now read today's and the task taxonomy papers.  You have also USED many 
visualizations with different interactions, including Tableau.    
Figure 1 showcases the primary components associated with human data interfaces consists of; user, instrument, and domain object. 
There is always an intermediary instrument that enables user to conduct necessary action (using Typology the manipulation such as selecting) . The interface/instrument itself will then execute command (such as in Tableau how GUI functionality is obfuscated with SQL done now known to user). This then produces response reflected in instrument which serves as reaction/feedback to user themselves.

## cee2130: Carlos Eguiluz Rosas

**Hypothesis and Technical Contribution**

The transition from WIMP to post-WIMP interfaces required a need to define a new interaction model that the principles of Direct Manipulation could not (completely) address. Beaudouin-Lafon's (BL for short) paper details a unique interaction model that "extends and generalizes" Direct Manipulation to introduce new graphical interaction techniques, provide a criteria for comparing them, and define spaces for exploring new ones.

**Strong Points**

- BL's paper provides historical context on the transition from WIMP to post-WIMP interfaces and uses it to supplement the need for better interaction models that would allow for designers of the time to create better suited interfaces in terms of indirection, integration, and compatibility. [pg. 1,2]
- BL overviews the interaction instruments of WIMP and post-WIMP interfaces and uses them as examples to communicate how such instruments could be improved for better interaction despite their inherent faults (ex. temporal offset). [pg. 4,5,6]

**Weak Points**

- BL's paper attempts to advocate for future applications and use (by designers) when it has yet to list Instrumental Interaction's limitations but proses the framework as being a (better) extension of a Direct Manipulation that has applications in other interfaces outside the scope of the paper. [pg. 3,7]
- Given the number of interaction instruments within (post-)WIMP interfaces, the overview could've been supplemented with some visualizations to visually map the abstract concepts to a physical or digital interaction. [pg. 4,5]

**Detailed Review**

- BL's theoretical contribution provides a new framework (i.e. interaction model), named Instrumental Interaction, for creating and evaluating graphical interaction techniques on post-WIMP interfaces. The paper covers the transition from WIMP to post-WIMP interfaces and calls for a new interaction model that, unlike Direct Manipulation, would encompass the growing number of graphical interaction techniques that can be designed on post-WIMP interfaces. BL's paper dives into the history behind the transition and glosses over previous frameworks (including Direct Manipulation) to claim how Instrumental Interaction can accomodate post-WIMP interfaces, which aren't described or given any examples in the history-section. Regardless, BL's paper defines the components of the interaction, namely the domain object and interaction instrument, and visually breaks down how the model represents an interaction between the user and the domain object via the instrument. Given the multitude of interaction techniques, it's useful that BL provides the criteria for comparing techniques. As someone who has witness the growth of personal devices from giant desktop computers to tablets, it's interesting how see how the criteria was used to expand and create new interactions on these devices. While BL's paper may be 20+ years old, its principles hold relevance in today's society as designers begin to explore how we should explore new techniques as devices and workspaces are gradually transformed and transitioned from physical to virtual settings.

**Characterization of "Interaction" in Human Data Interfaces**

- In Human Data Interfaces, "interaction" is characterized by how one engages with data and planes/views using the instruments provided by the graphical interface to allow the user to reach their end-goal. To summarize Heer and Shneiderman's paper, the interaction is afforded by some instrument that assists the user in incrementally evaluating their (subsetted) data. Like "tasks", there's a natural or intuitive flow from one interaction to another such that the sequence of interactions is translatable in the real world.

## yt2448: YY Teng

**State the hypothesis, and technical contributions**

Hypothesis: To make designing and implementing new interaction techniques more accessible to designers and developers, there needs to be a model-based framework that bridges interaction design and application with a set of principles. 

Technical Contributions: A new model (Instrumental Interaction Mode) that aims to set principles for analyzing interaction techniques, generate design space for new techniques and integrate for applications. (Note: this is what the author aims to do, yet I would argue unsuccessfully in later paragraphs) 

**Two strong points.**

1. The Instrumental Interaction Model offers a step forward to bridge the gap between interaction design and tools. Shneiderman’s 1983 principles derive from users’ needs, centers on users’ actions and interactions; while the new model proposed in this paper is more system centered, addressing the components of interaction with physical or logical instruments. It makes sense to have this new model that brings interaction design closer to system integration, responding to the hypothesis effectively.
2. The paper is clearly communicating to an audience who is familiar with the classic interaction models, most notably the Shneiderman’s 1983 model. It is rather bold to criticize direction manipulation as actually “indirect”, by creatively introducing the notion of using tools / instruments. The real-world tool usage analogy is quite creative and persuasive. 

**Two weak points.**

1. If the Instrumental Interaction Model is to “define a design space...for unexplored...new interaction techniques”, I question if there are limitations to its coverage. I suspect there are interaction design spaces that lie outside of instrumental interaction, such as interaction techniques (e.g. gestures) that are not instrument-based, or such as the design of physical instruments beyond logical parts only. 
2. The “descriptive, comparative and generative” criteria of a successful model, introduced on page 3, is not well supported in the body of the paper when detailing the model or analyzing using the model. It was only brought up again in conclusion, making this criteria sound quite empty. 

**Detailed review**

The paper is successful in translating Schneiderman’s user-centered model to a system-centered model, pushing interaction techniques closer to application and making integration of new techniques with existing devices more explicit. The concepts are strong in that they provide careful and detailed analysis and classification of components and properties in interaction instruments. They are inspiring as a comprehensive framework understanding of instruments, for designers analyzing existing techniques and generating new techniques. 

However, I would not consider them principles or rules as the authors attempted to call them. 
The reason being, they do not provide standards to what should or should not be done, nor offer any scale for evaluation. The contribution is useful in categorizing the components (domain objects, instruments, activating instruments, etc.) and axes (degrees of indirection, integration and compatibility) for design considerations, however, not for evaluation. 

As readers from the future, we now know that interaction devices and techniques have made significant progress in the past 20 years since the time of this paper. I might not stand in a fair perspective to make this comment, but the comment would be that there is a lack of future vision and imagination on the part of the authors. The paper focused its analysis on existing interaction techniques (WIMP and few post-WIMP). Although it mentions some up and coming new devices in page 6, it fails to have a prospective vision of what the near future might bring and how the proposed model can inform future developments.  As an example in our present day, touch screen devices support many non-instrumental gesture interactions. They also include 3D sensors such as gyroscopes that enable more degrees of integration than a 2D instrument defined to afford. 

To improve this weakness, the paper should provide more convincing evidence or reasoning that the Instrumental Interaction Model can be fitted to describe, compare and generate the designs of a wide range of interaction techniques on diverse devices. “Conclusion and Future Work” section points out this limitation by saying it  deserves future assessment. I would be curious to see the next development from this assessment and whether the model has stood the test of time in today’s opinions. 

   
**What characterizes interaction in Human Data Interfaces?**

1. Data of interests (What data is displayed) - A set of user actions classified by change of the data, such as select, filter, transform, etc.

2. Data representation (How data is displayed) - A set of user actions classified by changing expression of data, such as labels, colors, size, location, etc. 

3. Data relationships (How data is correlated / interacted with other data) - A set of user actions classified by changing data entity relationships, comparison, axes, etc. 

In each of the three criteria above, there is a level of agency (control and automation) between user and system that further characterize interaction. 

## awy2108: Alex Yao

This paper introduces a new interaction model called Instrumental Interaction which better follows the principles of Schneiderman’s Direct Manipulation. The hypothesis is that this model is 1) more encompassing of new interfaces, and 2) provides better ways of comparing interfaces.

Strengths
1. Good example in the “application of model” section to Search and Replace, considered a post-WIMP interface, to demonstrate a use case of the model.
2. Interesting discussion on the weaknesses of WIMP, especially in regards to Direct Manipulation, which motivates the rest of the paper.

Weaknesses
1. Overuse of definitions - every other word is italicized, symbolizing an important definition, to where it becomes difficult to keep track of all of them.
2. I feel that the design attempts to be far too general, resulting in many very specific sub-definitions to properly characterize instruments.

This paper reads like a philosophical text. I am reminded of my days in CC trying to parse out meaning from pages of definitions built on definitions. Reification? Meta-instruments? Meta-physics of morals?

The motivation for this paper seems to be the following: WIMP interfaces are no longer the only relevant interfaces as more interaction methods are developed (post-WIMP). Michel develops a model which better adheres to the principles of Schneiderman’s Direct Manipulation. In particular, Michel’s model emphasizes high coverage of different types of graphical interfaces and provides criteria for designers to compare/contrast interface choices. The two core components of “Instrumental Interaction” are domain objects (e.g. text in an editor) and interaction instruments (e.g. scroll bar on side). Each instrument has different axes from which they can be evaluated. For example, we can evaluate Menus against Keyboard shortcuts in terms of their degree of Indirection, Integration, and Compatibility. This gives designers a good basis to compare their choices and decide upon the best interface.

What characterizes interaction in human data interfaces?
 - Expressivity - Designers are often concerned with the best way to provide a certain mechanism in their interfaces which accomplishes a desired mechanical goal.
 - Ease of use
 - Intuitiveness/skill/familiarity - This is not brought up as much in the papers, but it’s interesting to think about the tradeoff between expressivity and ease of use. Tableau is particularly powerful because it supports higher degrees of skill. While parts are hidden in menus (perhaps not the best in terms of Direct Manipulation), an experienced user can generate very powerful figures very quickly. An analogy might be a violin, which is very unintuitive and difficult to use, but produces incredible music.


## ahd2125, Alan Du

The "Instrumental Interaction" introduces a new interaction model which
argues that user interactions with "domain objects" of interest are
always mediated by some kind of "instrument" (rather than thinking of
the the user "directly" manipulating these objects). The authors then
define a set of criteria to classify/categorize these instruments and
then use these to analyze other interaction techniques.


Strengths:
- The overall explanation of the instrumental anaysis section was very
  well argued. They walked through a number of different key concepts
  (action vs reaction, command vs response) in a really clear way with
  lots of concrete examples thrown in (e.g. scrollbars vs rectangle
  creation as spatial vs temporal activation).
- I particularly liked the conceptual idea of meta-instruments -- the
  authors rightly point out many common UI parts that are not directy
  related to core domain objects (e.g. menus and toolbars), and
  conceptualizing these as instruemnts that act on other instruments is
  a nice conceptual model for evaluating their efficacy.

Weaknesses:
- Although the authors presented a compelling critique of WIMP
  interfaces based on the principles of direct manipulation, it's not
  clear how Instrumental Interactions address these critiques. For
  instance, one of the critiques is that a complicated set of
  menus/dialogues is effectively recreating a slower and clunkier CLI
  interface, but it's not explicitly shown how Instrumental Interactions
  solves this. I assume this is supposed to be solved by "reifying"
  commands into new instruments, but this (1) wasn't made very explicit
  in the text and (2) isn't clear how this wouldn't juts replicate the
  problem (for genuinely complicated interactions with many orthogonal
  components, wouldn't having to interact many different instruments
  also just reinvent a clunky CLI?)
- I found the practical applicatoin of this framework (desigining the
  search interface) to be a little lacking. It wasn't super clear to me
  *how* using the Instrumental Interface led to this new
  search-and-replace design. Was it "just" that by explicitly
  identifying some of the instruments, they thought about modifing the
  scrollbar to have more feedback? I think more explicitly going over
  the design process (and not just analyzing the result based off of
  these framework) would be more illuminating.

#### Detailed Review

They begin with a quick overview of common WIMP interfaces and argues
that they often do not satisfy the "principles of direct
manipulation". This section was well-argued -- I particularly found the
argument that complex GUI tasks are "conceptually no different" from a
CLI (albeit slower and clunkier) to be quite compelling.

The key idea behind their model is to think of each user interaction as
being mediated by an instrument. This instrument decomposes the each
interaction into (1) the interaction between the user and the instrument
(and the reaction/feedback) along with the (2) the command that the
instrument then sends to the object (and the response sent back).

They then listed several axes to analyze instruments with:
- Amount of spatial indirection
- Amount of temporal indirection, arguing that lower temporal
  indirections are usually better. (I would've liked either an example
  where higher temporal indirection is better, or a more whole-hearted
  argument about lower temporal indirection being *always* better).
- The Degree of Integration. Unlike the rest of the paper, this wasn't
  really well explained (all of their examples only involved a 2D mouse,
  but didn't talk about how to think about discrete controls like the
  mouse buttons or a keyboard -- this is especially jarring since hte
  keyboard is arguably the highest DOF controller available to most
  people).
- The degree of compatibiltiy, which seems to be a subjective sense of
  how "physically intuitive" people think the instrument's control
  scheme is. I also found this to be poorly explained (e.g. they argue
  that scrolling with a scollbar has a "low degree of compatibility" for
  easons that are not clear to me -- their example about text sizes is
  much better).

I think these were decent criteria, but they seem to be missing several
other crucial properties of instruments: (1) how precisely can you
control it (typing in a precise numbe rmight be better than a slider
because it has much higher precision while giving up the degree of
compatibility) and (2) the overall bandwidth of the instrument
(potentially even measured in bits per second?).

The article then applies these criteria to sort through some standard
WIMP instruments (which was a generally good way of demonstrating the
concepts in action, although I question their characteriztaion of
keyboard shortcuts as "meta-instruments" -- things like CTRL-C for copy
don't really seem to match the definition of "meta-instrument"), along
with some "post-WIMP" interactions (which I glossed over, since I didn't
have the time to look at the cited literature to fully understand).

The paper finishes with an example of a search-and-replace interaction
tha I found unsatisfying (for easons mentioned above).

#### What Characterizes Human Data Interaction?

I'm not sure! Arguably I think almost all human interactions with the
computer are about interacting with data, so it's hard for me to come up
with unique properties about HDI that aren't true about general
computing. If pressed, I might posit:

- Scale -- HDI typically involves interacting with *lots* of data that
  needs to be summarized efficiently.
- Real-time processing -- HDI typically involves a human-in-the-loop,
  and so needs to (1) provide the appropriate controls, (2) provide the
  appropriate feedback, and (3) react quickly enough to not impede the
  user.
