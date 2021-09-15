### Instructions

Answer the three questions below.

1. Task models are still an active area of research.  In your opinion, what are important characteristics of a task model?  Contrast with what you thought "task" meant before reading the paper.  (1-2 sentences)
2. In terms of the characteristics above, in what ways does the paper's Multi-level Task Typology embody these characteristics as compared to prior task classifications? (1-2 sentences)
3. The paper implies that any interface is designed for a specific task.  Is this true?  If not, what might a "task-less" interface be? (1-2 sentences)
4. Pick an interesting visualization that you like (or a [final project from the 2021S Intro to Vis course](https://columbiaviz.github.io/2021s_w4995/)).   Describe its main visualizations in terms of the reading's task typology.  Upload a diagram if needed.  (1 paragraph)


Use the following template and add your review at the bottom of the page.

```
## YOUR UNI: YOUR NAME

1. Q1 RESPONSE
2. Q2 RESPONSE
3. Q3 RESPONSE
4. Q4 
  * Visualization/project URL
  * RESPONSE

```


# Reviews

## ew2493: Eugene Wu (example)

1. a task model should be able to do X, and help a developer do Y and Z.  Before reading the paper, I thought of tasks as XYZ.  For instance, ...
2. previous classifications were limited in such and such ways.   Brehmer's model succeeds in X because Y, and ...
3. I think that task-less interfaces are possible, for example X
4. Q4
  * https://observablehq.com/d/b3373a6bfee613e8
  * The purpose of this project is X.   Its main visualization is Y.  It embodies 3 tasks, X Y Z.   Description of each task


## hp2565: Haoran Pu

1. Without prior knowledge, I believed the important characteristics are modeling a pipeline of tasks to minimize executing effort. After reading the paper, I realized that is a completely different topic, and here we are referring to categorization of tasks based on the purpose of interest "how, why, what, input/output" disentangled from specialized background knowledge, as well as specifying those actions in a logical flow.

2. For tasks disentanglement, this technique applies a set of abstract taxonomy to describe people's interaction with data. And for logical flow, the author embeds the logical sequence "why, how, what" to chain those events to achieve both an overview and in-detail descriptions of a user's flow of tasks.

3. No. "task-less" interface might be a generic data visualization tool where users can specify the abstract flow by the grammar, and then the placeholder visualization is generated which requires additional domain-specific datasets. (Assuming input/output can be codified as well.)

4. [The Environmental Impact of Bitcoin](https://carbon-implication.uc.r.appspot.com/) Here I believe there are actually two stages going on: **data exploration** and **the actual visualization work**. For data exploration, the intent (why) is to find/generate the columns of interest as well as insights generation, via standard data transformation techniques such as select, filter, and aggregate. And once columns and insights are found, the user would like to perform a lookup action, then encode and rearrange the features with written narratives to make the comparison between BitCoin environmental impact and others. Here is the diagram showing the process.

![Diagram](https://github.com/lambda-delta34/Images/blob/main/Diagram-Review1.png)

## sc4917: Samuel Coburn

1. In agreement with Brehmer and Munzer, I am of the opinion that the context surrounding a specific task is vital to our understanding of how researchers understand and learn from users’ interactions with data visualizations. In addition, the actual mechanics of the task (described in the paper as the “how”) along with the information presented to the user (the “what”) are obviously critical to a task model, as they are the means and the product of a user accomplishing their goal. Prior to reading the article, I would have described a task as the actions and result of those actions in order to achieve a goal. 
2. While Brehmer and Munzer acknowledge extant task models’ inclusion of how users interact with data visualizations and the results they receive, they are critical about these models' exclusion of the context surrounding users’ interactions. The inclusion of the total user context (the “why”) gives insight into the reasoning for a user’s interaction with a data visualization tool (enjoyment, discovery, or otherwise), provides the method through which the user discovers useful information, and details the intended process through which the user compiles and processes the data. 
3. Following the definition of task in Brehmer and Munzer’s paper, I do not believe that it is possible to have a “task-less” interface. Brehmer and Munzer’s definition of a task is all-encompassing, describing why and how someone would interact with a data visualization along with the information with which they are presented; as of answering this question, it is difficult for me to imagine an interface that essentially does not have a purpose, does not have a method of interaction, and does not provide the user with any information.  
4. Q4 
  * https://observablehq.com/d/bb382d50701a2bf4
  * For this question, I will be analyzing the 2021 Data Visualization final project “TikTok on the Spot” as I am an avid user of both Tiktok and Spotify. The goal of the project was to determine whether or not popular songs on the social media platform TikTok impact the number of streams of the same song on the music streaming service Spotify. The main visualization for the project is a graph showing the most streamed songs on Spotify and whether or not the song was trending on TikTok during the time period of 2019 through 2020. The graph is paired with a table listing the songs in order based on streams on the specified date with accompanying information for both platforms. “TikTok on the Spot” presents its data graphically for a user’s enjoyment. Through scrolling their cursor over the graph to view data points at specific intervals in time, the user is able to browse trending Spotify songs, allowing the user to identify popular songs while comparing the streaming counts to other trending music. The main method of interacting with “TikTok on the Spot” is through navigation, specifically by scrolling over the graph as mentioned earlier. As a result of their navigation of the graph, the user is shown Spotify streaming numbers for three classifications of songs: songs trending on TikTok, songs not trending on TikTok, and songs not on TikTok. As mentioned earlier, the user is also presented with values depicting the number of streams for each trending song. 

## zl2891: Charlotte Li

1. According to the Brehmer and Munzner's paper, a task model should be able to capture **why** a task is performed, **how** the task is performed and **what** are the inputs and outputs of the task. These specifications should help developers analyze user behaviors and design systems. Prior to reading this paper, I thought of tasks as objectives, such as the main "task" of ggplot is to facilitate chart-making.
2. Previous classifications of task are limited in that they either provide a low-level classification which describes **how** a task is performed or they provide a high-level classification which describes **why** a task is performed, but fail to bridge the gap between these characteristics. Most of them also provide an atemporal classification or tasks. Brehmer's model succeeds in closing the aforementioned gap and allowing local independence in sequences of task through providing specific terminology for each characteristic of a task and defining the input and output of a task.
3. A possible task-less interface that comes to my mind is Giorgia Lupi's visualizations, especially in [this](http://giorgialupi.com/bruises-the-data-we-dont-see). This interface seems to serve the general purpose of expression but not much interaction, but it also in someway borders the definition of interfaces. 
4. Q4
  * [uncertainty-looms-as-student-jobs-are-disappearing-during-the-great-lockdown](https://www.columbiaspectator.com/eye-lead/2020/05/15/uncertainty-looms-as-student-jobs-are-disappearing-during-the-great-lockdown/)
  * The purpose of this project is to examine the impact of COVID-19 on internships offered by companies of varying sizes in different industry. Its main visualization is the lede interactive bubble chart. The visualization has possibilities for many different kinds of tasks, but I will discuss how the different steps of the scrolly-telling informs several different tasks motivated by _present_. 

![images](https://github.com/shallotly/images-for-HDI/blob/main/IMG_1413.jpg)
The first step in the scrolly attempts to present general information about the companies that canceled internship because of COVID with company sizes encoded by size of individual bubbles, and industry encoded in color and cluster. The second step presents a few biggest industries that are impacted. The third step shows the industry with the most companies impacted. The fourth step shows that within the industry that has the most companies impacted, majority are smaller companies. Lastly, the fifth step shows that among all of the companies, most companies that are impacted are smaller companies. With the step by step walk-through of the originally complex data space, the visualization presents several discoveries about the impact of COVID on internships in different industries to readers.

## cc4651: Chuhui Chen
1. User’s intention and methodology are crucial in a task model. Before reading this paper, the task is merely an instrument that leads the user toward the final goal. I never thought a task has such complex characteristics where can be described so differently such as low-level characterization and high-level characterization. 
2. Authors introduce an architecture that demonstrates both “how”, and “why” at the same time whereas prior works often represent only either one of them. They also argue that local dependency is more useful than a sequential or cynical model which assumes global dependency where it might be inapplicable.
3. a task-less interface might exist depending on the degree of specificity. We may say a general visualization tool such as Matplotlib to be an interface without a specific task since it merely plots any given input without background knowledge.
4. Q4
     https://observablehq.com/d/bb382d50701a2bf4
     This project exam the existence of the positive correlation between Spotify steam and the TikTok trend of songs. The main visualization is a curve plot where Spotify stream is the Y-axis and Time is X-axis. The data are classified as Trending on TikTok, not Trending on TikTok, and No TikTok. There are two separate tasks. First, users pick a range of time at their interest(default from Jan/2019 to Jan/2020). The output of this task will then feed into the visualization task which displays data in two methods. 1. a curve plot where the user can see the correlation directly 2. after selecting a specific time, Top 20 Spotify Songs and TikTok Audio data is displayed as a spreadsheet.
![](https://github.com/CC613/HDI-Images/blob/main/review1.png)

## kg2949: Kevin Gao

1. After reading the paper, I believe that a task model needs to be able to model the process of accomplishing a task, although each individual task model may vary in its own definition of what constitutes a task and where/when each individual task begins and ends. A task model should help the developer analyze each component of a larger ‘task’ and identify niches to improve upon.
Before reading this paper, I took the definition of a ‘task’ to be a goal to be accomplished or ‘something’ that needs to be done but as one combined (one large step) instead as a functional combination of smaller tasks- I think the formal analysis and breakdown that this paper assigns to the ‘task’ of data visualization allows for a structured analysis into how larger meta-tasks are accomplished and can allow for more narrow applications and optimizations to be made when designing new data-visualization systems. 

2. Previous models were limited in that they would either consider only low-level tasks or high-level tasks and failed to consider how a user’s motivation and background might affect their experience of a task. In that the Multi-Level Task Typology offers a framework for considering each component of the data visualization process, and that the framework considers the motivation of the user (why) and a measure of the user’s knowledge (search) in creating a visualization, it accomplishes the goal of a task framework.
The offered improvement is that the Multi-Level Task Typology offers especial attention to the user’s motivation, which is a characteristic that previous frameworks do not consider or overlook. 


3.	I would argue that owing to practical and economic realities, any interface deliberately designed by an intelligent agent would be designed for a specific task or a set of tasks. An interface designed for use in a commercial product would seek to fit or address an unmet market niche/task otherwise such a product would not be profitable and thus no motivation would exist to create such an interface. If we were to consider the argument for seemingly pointless interfaces made by a human/intelligent agent, said interface would be motivated by the task of enjoyment (which we could also extend to cover art projects and the ilk).
When considering a situation where a ‘task-less’ interface might arise, we would likely need to consider ‘interfaces’ in the context of the organic world, such as by considering a forest as a ‘designed’ ‘interface’ with the task being to gather food - a forest isn’t really made to make it easy to gather food. Even in the natural world however, evolutionary theory posits that any feature of an organism is likely ‘designed’ for some task, be it camouflage to hide from predators, shells for protection, etc.

4: Analysis of Task Model when applied to extant visualization task: 

![](https://images1.mtggoldfish.com/uploads/ckeditor/pictures/2790/content_vchallenge-9-4-archetypes.png)
![](https://images1.mtggoldfish.com/uploads/ckeditor/pictures/2791/content_vchallenge-9-4-subarchetypes.png)

The purpose of this project is to present a visualization of the current most played/top performing decks in the Vintage format of the card game Magic: the Gathering. It’s main visualizations are a set of bar charts detailing both the event metagame breakdown (on top, showing the number of players playing each deck at a recent event), as well as bar charts on bottom, which show the win-rates of each deck. This entire task would be one task according to Brehmer’s model, similar to the example given of a chloropleth map. 

Task 1: Gathering Data. The first operation Joe would have needed to perform would have been to extract the raw won-loss records and decklists from the tournament reports. <br>
<br>
Why: Produce. Intermediate step for generating data for use in later steps <br>
How: Derive (From raw tournament data, derive categorical archetype labels for each deck) <br> 
What: Input: List of winning decklists and win-loss records <br>
      Output: Categories of decklists and associated won-loss records for each category <br> 


Task 2: Visualization Creation. After extracting won-loss records and deriving categorizations by decklists, create visualizations as seen above. 

Context: The writer of this article is Joe Dyer, who is well-known within the Magic community. These visualizations are a regular feature in his columns, so he would know the target of his search a priori, and he would also know the location of these tournament results a priori, so we can safely assume any searches conducted for this visualization would be a lookup operation. 

Why: <br>
Consume: Present (He wants to present this data to inform his readers about the state of the Vintage Metagame) <br>
Search: Lookup. As noted above, Joe Dyer is experienced in the field and would know both what data he is looking for and where to find it a priori <br>
Query: Compare. In this example, he’s looking to compare the relative performances of each deck relative to one another similar to how the choropleth map compares the performances of presidential candidates. <br>

How:  <br>
Encode: From the processed data from task 1, Joe creates these metagame analysis charts <br>

What: <br>
Input: Output of task (1), summarized categorical data with win-loss records <br>
Output: Visualization graphs of metagame performance as shown above <br>


## by2297: Ben Yang

1. Before reading the paper, I thought that tasks were simply actions that provide an end output or some change in the state of the world, whether they be beneficial or negative. After reading the paper, which states that "what", "why", and "how" are all important characteristics of a task model, I realized that this definition focuses only on the end goal and learned that both motivation and granularity are also important to specifying the task; motivation (AKA "why") allows to pick the appropriate action to take and granularity helps us further specify our action, adding hierarchy to our understanding of the task.
2. Prior task classification systems would either focus entirely on high level abstraction or low level abstraction, but not be able to meld the two together, whereas the presented task classification system can precisely do using the "what, how, why" system. For example, Mullins and Treu (1993) is a task system that has an extensive taxonomy focusing on low-level abstractions while disregarding the high-level abstractions; Springmeyer et al. (1992) is another system that covers the "how" and the "why," but again doesn't cover the hierarchal structure of tasks, and makes no high-to-low level abstraction distinction.
3. If an interface is "designed," then it must have been "designed" for some purpose (in other words, a task). If we look at the definition of an interface, we know that we must be interacting with "something" on the other end of the interface - furthermore, there must be some inherent purpose in interacting with anything. To ask a rhetorical question: why interact with something if you don't have an end goal in mind (I'd also like to note that interacting to explore still has a purpose)?
4. Link to the visualization: https://www.populationpyramid.net/china/2021/

This visualization gets the population pyramid of China (or any particular country). Suppose that the data on hand is any country's census data. Then the task breakdown would be as follows:
- Why: Present -> Lookup -> Summarize

Given our dataset, we are not producing (transforming) the given data. Furthermore, we are not discovering new data or enjoying the data, we simply want to present a succint visualization of some population demographics. Next, assuming that we have all the census data on hand, we simply need to lookup our data. If we did not have this data on hand, we would have to locate it. Browse and explore do not apply here, since we know the target (i.e. population demographics). Lastly, since we aim to aggregate census data, we are summarizing it.

- How: Encode + Filter + Aggregate + Annotate + (Record)

The main "how" here is Aggregate. This is because we have census data on the individual level, but we would like to aggregate it across a multitude of age ranges. Filter would also apply here, since we would need to repeat the task for both males and females. This aggregate data would then need to be encoded so that each "person" represents a sliver of the bar presented in the population pyramid. Furthermore, if you hover over the bars in the pyramid, we get small results about the exact number of individuals represented by the bar - this is annotation. Finally, the visualization might be "recorded" so that the pyramid need not be updated heavily after the addition of new census data.

- What: [Census Data] -> [Bar Graph]

As mentioned before, our census data is our input (which again, is an assumption), and we output the population pyramid as a visualization.

## sj2670: Shida Jing

1. The most important characteristics of a task model is to answer why is a task performed, how is a task performed, and what does the task produce and take as inputs. It also should establish dependencies between tasks in a sequence. Ultimately, it should help the developers understand both high level and low level details of a task. Before I read the paper, I thought task model simply referred to the output of a task and nothing more.

2. The prior task classifications leaves a gap between the high level and low level details of a task. It also cannot describe relationships between a sequence of tasks. Moreover, it cannot cover as much (such as the “derive and annotate” issue in the paper for the text classification tool example). The typology model discussed in the paper avoid these problems by giving “consistent lexicon for tasks in terms of why, how, and what” (section 6.1). It also makes clear distinctions between ends and means, in the sense that it created a framework for describing a sequence of tasks.

3. I think it is true. Any interface must be able to tackle some sort of tasks to be non-trivial. And whatever that task is, that is the specific task the interface is designed for.

4. The visualization I picked is located here:

https://observablehq.com/d/b3373a6bfee613e8

I’m focusing on the first 2 graphs of the webpage. Specifically, “United States UFO Sightings from 2013 to 2014” and the “Time of Sighting” graph that comes right after it. 

For the “why” part, I would label it as “present, browse, summarize”. The visualization is done as part of a class project. The goal is to present to the professor. The location is known (United States), but the target is unknown, so this is a browsing task. In the end, a set of interesting targets are produced, and hence we are summarizing them. 

For the “how” part, I’m labeling it as “annotate, arrange, aggregate”. The UFO sighting data are aggregated according to year and location. Then the data was arranged by chronicle order and by their locations. The data was then annotated by day/night time difference. 

For the “what” part, I label it as “input: UFO sighting records. Output: bar graph and map graph visualizations of sighting location and time.”


## jat2164: Jeff Tao

1. I agree with the authors that one of the most important characteristics of a task model is its portability to different domains and the degree to which it enables descriptive, generative, and evaluative analysis of visualizations. I previously understood a "task" to be defined (in the context of HCI) broadly as the actions that a user needs to perform in order to achieve a "goal", where a "goal" is a desired end state in a system (e.g. a goal is for the lights to be on, the task is to flip the light switch, and the physical design of the switch is the interface), which is a definition that is far too general and abstract to have the analytical properties that the authors seek.
2. The task model defined by Brehmer and Munzner contributes two major improvements in generality and analysis over previous task models. First, it unifies "why" and "how", which were disjoint in previous models, and introduces a provision for explicitly including "what" is visualized in terms of inputs and outputs. Second, it models complex tasks as sequences of simpler tasks, for which the "what" mode of analysis is important as inputs and outputs of adjacent steps may be interdependent.
3. Brehmer and Munzner's model of visualization tasks is broad enough that it even encompasses those interfaces that we might not typically consider as goal-oriented, especially through its inclusion of the "enjoy" mode of consumption and the "browse" and "explore" modes of search. I find this convincing and don't believe that it is possible to design a "taskless" interface.
4.
  * https://paidtoplay.fun/
  * Task 1 of this visualization allows the viewer to select an individual streamer and view their profile, as well as a bar chart of data of a particular dimension (selected in Task 2). Technically this bar chart allows the user to `Compare` data points across time for the selected user and dimension, but I consider this to be disconnected from this task, as it's actually a `Change` in visualization for the same data represented in Task 2.
  
    Task 2 of this visualization (which comes lower on the page, but technically provides input in terms of filtration to Task 1) allows the user to `Filter` streamers according to a few dimensions (gender, nationality, age), `Select` a data dimension to visualize, and to view a comparative heat map of the filtered/selected results. The output from this task is used to dim the avatars of those streamers who have been filtered out and to select the bar graph dimension in Task 1, though I'm not convinced that this actually qualifies as a sequence of tasks because it's not as if the output of Task 2 aids in comprehension of the bar graph in Task 1. Rather, they merely share the same configuration interface.

    ![paidtoplay.fun typology](https://speculative.s-ul.eu/0pa59Zek)


## yl4897: Yuzhao Liu

1.
Before reading the article, first of all, I thought a task model needs to be informative to express enough information detail to both users and developers. So that everyone can fully understand the requirement to avoid potential bugs. Secondly, a task model also has to be structural to help developers understand the overall frame and to guide them develop the product in a correct manner

2.
The paper’s multi-level task typology suggested a new way of interpreting the connection between users and developers. Unlike the prior task models that solely focus on the singular level or aspect of a task, and lacks connection between low-level and high-level tasks, this multi-level task typology introduces the “gap-filling” structure by making connection between “why”, “how”, and “what” aspects of the task to strengthen the reasoning about design alternatives

3.
At the first glance, I did believe there exists a “task-less” interface. As I read through Brehmer and Munzer’s multi-level task structure, I believe all interfaces can be eventually categorized into either “why”, “what”, ,and ”how”. It is just a matter of time for us to discover the purpose of it. Although some interfaces may not express their structure in a clear way, for instance, an interface may have chaotic structure which guides the users to nowhere, but the users who browse through the whole interface might have an intent of having fun clicking or viewing stuffs here and there. This behavior can be categorized as “enjoy” in the “why” level. This is just one example of obscure-task interfaces, and I believe others can be applied through this way as well.

4.
I’m currently using a website https://www.nowinstock.net/videogaming/consoles/sonyps5/ to track PS5 restock information. The interface design consists of two main sections where the first one repeatedly tracks and displays the restock information on different retailers’ websites, and the second section to have all the interface users get involved in the discussion board where they can share their ideas and rumors on PS5 restock info. I have attached the detail explanation to the graph.
![Diagram](https://github.com/lyz9518/6998_sys_for_hdi/blob/main/ps5%20restock%20task.png)

## hz2653: Hazel Zhu

1. Before reading the paper, I thought of a task as constitutive of its goal and its means of attaining the goal. After reading the paper, I find Brehmer and Munzner’s construction of a task model more appealing, with task model having three critical parts: the goal and intention of the task (“why” it is performed), the methodology of completing the task (“how” to perform it), and the data used for the task (“what” is inputted and outputted). It is also important for a task model to disentangle from domain-specific languages so that practitioners can focus on the questions of data visualization design and evaluation.

2. Most task classifications have two major problems: 
*  There is a gap between classification systems for the low level and the high level of abstraction 
*  Most systems don’t have a way to express sequences or dependencies between stages

The model by Brehmer and Munzner provides a multi-level classification system with “how” describing the low-level and “why” describing the high-level. The explicit highlights of inputs and outputs (“what”) connect different stages and illustrate the dependencies between them. Also, their proposed model is general and all-encompassing, which broadens its applicability to most tasks.

3. I think it depends on the definition of a task.  While I feel that any data visualization process has to have certain methodology and input/output in order to present the data, it is not necessarily that the visualized data is for a specific purpose. For example, a graphing calculator may simply plot the user’s input without the need to present, discover or enjoy (yet one can also argue that in this case, the purpose of visualization is simply to show the graph).

4. https://observablehq.com/@columbiaviz-s21/rap-over-time-april-12
The purpose of this project is to show how the linguistic elements of rap have evolved for the past 42 years across four different eras: the foundation (1978-1988), the golden (1988-1998), the millennial (1998-2012) and the zoomer (2012-present). There are three main visualizations in this project:
        1. Show the occurrence distribution of the 100 most popular words used in rap for each era
        2. With the user entering a word, show its occurrence in each era
        3. Show the connections of the common themes in each era using a chord diagram
As I feel that all these three visualizations can be abstracted with the same kind of model, I will be using one diagram to illustrate my breakdown of the tasks.
![](https://github.com/Hazel-Zhu/ADI/blob/e9c2fb7ecaa226f5aaa8b05d145690d9628df2e3/images/task-typology.png)

## sl4922: Su Li

1. The important characteristics of a task model is that it should be able to answer the why, how and inputs/outputs of any task abstractly, independent of domain-specific information. My initial understanding of task is that it is a piece of work that once complete will provide some benefit for a bigger project, which can be see as the why aspect of the task model typology in this paper.

2. By adding layers and fitting aspects of tasks into individual layers, this paper classifies tasks by analyzing why/how/what component of a task separately. Layers in why aspect allows this paper to abstract both high level and low level tasks while layers in how aspect allows this paper to fit methods into categories. while prior task classifications span how and why aspects of a task, this typology also support what aspect (input and output), which can be used to describe a sequences of tasks.

3. No, play/enjoy is being considered as a why aspect node in this article. There isn't a task-less interface.

4. Q4 
  https://paidtoplay.fun/ is a visualization showing the breakdown of top 100 streamers on Twitch. Its visualization can be used for many tasks. For example: 
![IMG-4-C632-BD40-F28-1.jpg](https://i.postimg.cc/VLGDShzv/IMG-4-C632-BD40-F28-1.jpg)



## sc4294: Shelly Cheng

1. Task model: In user interface design, task models describe “how to perform activities to reach users' goals.” It can be a diagram of steps users need to go through and the decisions they have to make along the way. 

2. The task model above emphasizes the aspect of how, while Multi-level Task Topology also asked the question of why a task is performed and what the task inputs and outputs are.

3.  Given any interface, it will serve a purpose, i.e. why, and if users have interacted with it, it will task models. Even interfaces users don’t need to interact with, for example, an art piece in the museum, they are still consumed, i.e. enjoy, based on the paper’s Multi-level Task Typology. Therefore, it’s hard for me to imagine a “task-less” interface.

4. Q4
  * https://syntagmatic.github.io/parallel-coordinates/examples/brushing.html
  * The link is a parallel coordinates plot based on a car dataset, which allows users to brush different axes to filter the data and drag the axis to arrange the axis. The main task of this visualization is to help users understand the relationships between different attributes through encoding and interaction. ![diagram](https://lucid.app/publicSegments/view/cc56da6b-e847-49d9-833b-e0a171136dcf/image.png)


## cee2130: Carlos Eguiluz Rosas

1. In my opinion, task models are defined by how well they abstractly represent tasks and express complex ones as "sequence(s) of simpler and interdependent tasks" (ex. present, select, input) and vice versa. [pg.1] These models view tasks as sequences of one or more components that describe the interaction's journey from the end-goal (why) to the procedure required to achieve such a goal (how) to which elements are involved and shown in the procedure (what); this description contrasts with my initial assumption where I viewed tasks as a whole rather than of many parts.
2. Compared to prior task classification models, Brehmer's model succeeds in providing disjoint classification levels due to clear distinctions and restrictions of tasks-types (i.e. why, how, what), explicitly integrating the "why" with the "how" and the "how" with the "what" by showing the interdependence between each pair of task-type, and adding value to the "why" by incorporating the user aspect of a data-interaction. [pg.2,6]
3. After reading Brehmer's paper, I agree that all interfaces are designed for a task, at minimum to perform some low-level or simple task such as accepting input regardless of the consumer's background/prior-knowledge. Because the "why" tasks (ex. present) depend on "how" tasks (ex. select) which depend on "what" tasks (ex. input), an interface that doesn't incorporate the "what"-task wouldn't be an interface which is a contradiction. 
4. Q4
  * Rap Over Time - A Textual Data Analysis --> https://observablehq.com/@columbiaviz-s21/rap-over-time-april-12
  * The projects aims to visualize the 42 year "evolution of the linguistic (text) elements of rap" music according to 4 predefined eras. One of the main visualization "Zoom by Era" square treemap which showcases the distribution of the top 100 (key) words within a selected era along with each word's usage count. This visualization embodies two tasks which, for the lack of better terms, will be labeled as "Produce Data" and "Visualize Data". In "Produce Data", the designers aimed to _produce_ the distributions for the top 100 keywords within each era by _deriving_ (i.e. calculating) the usage count of each keyword, _arranging_ the words in order within each era, and _filtering_ for the top 100 words in an _inputted_ dataset of rap lyrics pertaining to the 10 most popular artist of each era. In "Visualize Data", the designers aimed to have users _enjoy_ using a tool that allows them to _explore_ popular keywords of each rera and _compare_ which terms were most popular by having users _navigate_ between a between-vs-within view of the eras and _select_ an era to see which words are most used according to their count; _inputted_ data from the previous task to _output_ a square treemap. 
![Carlos Tasks Diagram](https://raw.githubusercontent.com/ceguiluzrosas/Data-Dump/master/Screen%20Shot%202021-09-14%20at%2010.28.11%20PM.png) 

## yt2448: Yuanyang (YY) Teng

1. Before reading the paper, I think about tasks from a perspective taken from human factors in engineering. Tasks are the specific actionable units bridging between users’ goals and product design. Users’ goals and product design are both subjective and contextual. Task analysis can provide an objective measure on users’ performance and the product’s usefulness. 
The paper characterizes tasks with “why”, “how” and “what” in a multi-level typology. This contrasts the task’s objective and static characteristics from my prior understanding, and inspires more possibilities on the context and fluidity of what task can be. It aligns closer to my learnings from UCD methodology, where “why” aligns with the outcome from contextual needfinding to define users’ goals with motivations, and “how” aligns with the process to synthesize and ideate for potential solutions (“what”). Further, it reconciles differences between low-level (objective) tasks and high-level (UCD contextual) tasks, and defines the difference as a multi-level continuum.
I have never thought about data in the same way I learned about UCD and HCI, this is very interesting and mind-opening. 

2. In prior task classifications, low-level lacks context and motivation, and high-level lacks specificity. The paper’s Multi-level Task Typology fills the gap between the two extremes, by using “why” to describe motivation, and “how” to describe specificity. Any level of a task can be characterized and described without ambiguity using this model. 

3. I think it is debatable. The debate would introduce the human-computer mixed agency issue, which changes whether a task is defined from human or computer’s perspective. For instance, if an interface continuously displays random data for users’ consumption, we could argue that, in the user's agency, the task is a high-level one -  “why”: “discover”; “how”: “navigate”; "what": random data.  However, we could also argue that in the computer’s agency, if the user has no clear intent - no “why”, the interface would have the agency of enabling the user to perform a variety of “how”s: navigate, select or any random user manipulation the interface offers.  Perhaps there is room to argue that this case makes a “task-less” interface.

4. * Foreign Ministers: World Diplomacy in 200 Years from 2021S Intro to Vis course https://kokedison.github.io/Data-Vis-A5/
   * The visualization affords multi-level tasks. 
On a high level, the user can (why) enjoy by (how) navigating down the 200 years timeline, looking at the different colors on the timeline and getting a sense of the general pattern of life events, or simply enjoying the colors. (what) Inputs: numberings of the 200 years, nations of great powers, life events of the ministers related to the years and nations.
On a mid level, the user’s pointer may happen to land on a year and the interface would afford (why) browse the foreign ministers by (how) selecting the year or the circles. (what) inputs: images of foreign minister portraits, texts of the historical event for each year.
On the low level, the interface affords (why) compare two or more foreign ministers from the same year, same country or same color legend, by (how) filtering the visual features. (what) Inputs: names of the ministers, and texts of their biography.


## cy2583: Chenzhi Yu

1. Before I read the paper, I thought that a task would just be constituted with: what input will I get, and what expected output should I produce. So basically just the **_what_** part in Brehmer and Munzner's paper. But after reading the paper, I agree with what the authors proposed, that the important characteristics of a task should include descriptions of: **_why_** (want to perform the task), **_how_** (to perform), and **_what_** (are the inputs and outputs constraints of the task). This way, there will be less ambiguity and would make it much clear about what exactly should be implemented for the practitioners.
2. The typology in this paper is constructed based on lot of prior task classification designs, 5 of which that contributed the most are listed in Section 5 in the paper. Building based on the prior works, with the purpose of task analyzation, what the paper proposed has a hierarchical structure that distinguishes all three **_why, how, what_** clearly without too extensive taxonomy or taxonomy that might cause constraints to **_why_** part.
3. I believe that's true. The existence of a human created interface means that there are designed steps/tasks it can perform. Even a board serves the task of letting people write on it or telling people there is no updates. Whether it work as designed or not does not influence the fact that it is a "task-intended" interface.
4. url: https://williamsinstitute.law.ucla.edu/visualization/lgbt-stats/?topic=SS&showCounties=true#density

This visualization project consists of 5 visualization tasks exploring the demographics of same-sex couple population. Since there's five so I will just use the order as the referencing name.

The main visulization is the first task "Population Density of Same-sex Couples: United States
". But if you make selections in the task two, you can see the corresponding update also appear in the first task and vice versa. So I'm just going to describe the two as a whole task (but will still refer the two as task one and two).

    -  Why part: Enjoy -> lookup, locate, browse(e.g density of counties in certain state), explore -> identify, compare
    - how: Encode -> select, navigate, change, filter (combining task two) -> Annotate, import (combining task two), derive (combining task two)
    - what part: 
        - inputs: location, gender, race
        - outputs: corresponding data of the remaining inputs
        
        
Task three and five are simple visulization:

    - why part: Enjoy -> explore -> compare
    - How part: encode->select, change(both just for task 5)-> Annotate(3), import(5) 
    - what(for task5): 
        - input: Statistic to Compare
        - output: the wanted statistic
        
Task 4: 

    - why: produce->explore->compare
    - how: Encode, record
    - what:
        - input: rank criteria
        - output: corresponding ranking
## Ciaran Beckford - cab2299
1. A task model should include: what the task to be completed is, how it should be completed, and why it is being completed. Before reading the paper I would have said that a task model should include how and what, but only after reading do I agree that the model needs why as well.
2. Matthew Brehmer and Tamara Munzner in _A Multi-Level Typology of Abstract Visualization Tasks_ hypothesize that there is a gulf in the extant classification systems of describing tasks, particularly with regards to data visualization, and that a typology that can answer the questions of why, how, and what will fill that gulf. Related works in the field have classification systems that emphasize the relationship between the questions of how and why, but this paper’s typology seeks to include the question of what -- describing “the input and output tasks”.
3. An interface that simply displays raw data may be considered “task-less” as there are no ways for the user to “consume”, “produce”, “search”, or “query” the data and there are no ways for the user to “manipulate” or “introduce” the data. 
4. For one of my projects in 4111 - Introduction to Databases, we used Neo4j -- a graph database -- to visualize the relationship between the characters in the television series A Game of Thrones. The task involved me “generating” the relation of Sansa Stark’s fiancees/husbands and everyone who they have killed/been killed by. I generated this relationship by using a query that would produce a specific set of nodes and relationships. This aspect of my task describes why I performed this task. After the graph visualizer generated this query, I needed to export this visualization for my homework thereby “recording” my data. This aspect of my task describes how this task was completed. Finally, I turned in the query, my input, and the graph, my output, describing the what aspect of my task. https://imgur.com/a/Ziwn8HY.jpg

## tc2963: Tiffeny Chen
1. The important characteristics of a task model that aids with classification of tasks: 1) why: focused on the purpose of task being performed, how: task is performed/methodology entailed, and what: they pertain to(task’s outputs and inputs). My original conception of task was misguided in focusing on the ‘what’, being accomplished and primarily focused on the outputs rather than even inputs required. The typology described describe how task models should accomplish the specificity of low-level task interactions typically focused on how a tasks is performed, in addition to high-level classification systems which focus on the why (with added linking of task sequence by considering the what of tasks’ operations). Task models are purpose driven methodologies. 
2. Similar to Roth’s taxonomy (2012), Multi-level Task Typology encompasses the notion of why, how, and what with relations to tasks. Parallels from Roth’s basis of Norma with Multi-Level Typology: Objectives || Why?, operators || How?, operands  || What. This was unique from previous publications that focused either on low-level or high-level task classifications without interconnecting their rationale. However, Brehmer and Munzner’s model succeeds even Roth’s as it eliminates the spatial constraint on operands which prevents comparison. The multi-level typology also is lacking in that the objectives defines the end goal but not exactly the purpose of user’s intentions. 
3. Yes, the main objectives depicted in the buckets of present, discover (generate/verify), and enjoy indicates that interfaces are always designed for a specific task in mind (even if it’s not traditionally display of visualized data). For interfaces that seemingly have no purpose, it may mean that you are not the intended user but it fulfilled the purpose even for just the design in terms of play/enjoy.
4. https://flowingdata.com/2015/12/15/a-day-in-the-life-of-americans/ 
This visualization showcases the breakdown of American Time Use survey and uses data to simulate a day for 1,000 Americans, showcasing proportions of what Americans would be doing to the minute. 
Task Breakdown:
- Why: discover (as the author had predictions for when people were asleep and predictions of activities done at designated times of the day)->browse (wanted to see granular details for how a single person contributes to these larger behaviors. Location is known as it is confined to the sample)-> summarize [majority frequent activity done at any given time] 
- How: encode (data points as dots in simulation) / manipulate -> arrange, change, aggregate / introduce -> record 
- What: Input--- American Time Use dataset Output--- simulation/viz showcasing relationship of population of Americans and time   

## awy2108: Alex Yao

1. A task model should be persona-centric and holistic, and tasks themselves should interconnect if they logically relate to each other. A task should capture sufficient technical detail while also maintaining a general picture on the “personas” (people’s backgrounds + motivations) involved. Prior to reading the paper, I thought of a task as a technical specification with user requirements to be fulfilled.
2. One incomplete example is Heer’s taxonomy which provides 12 classifications divided into 3 top-level categories around data spec, view manipulation, and analysis+provenance. Brehmer’s typology is a superset, encompassing these types under the “how” branch but also adding the “why” and “what” to capture a user’s specific motivations.
3. A “task-less” interface might be one that becomes dissociated from its original task. I’m not able to find a good concrete example of this, but one could imagine an interface designed with a task in mind where users find a way to use the interface instead for art or entertainment.
4. Aaron Koblin is one of my favorite digital artists. He has many interesting pieces dealing with crowdsourced art, sculpture + data interfaces, and visualizations. One of his visualizations is “Flight Patterns.” http://www.aaronkoblin.com/work/flightpatterns/index.html 
The visualization is presented as “art” with many frame renderings using different encodings. A viewer browses the visualization knowing it refers to the US and mentally juxtaposing a map. There are many interesting conclusions, from the sudden fade in flight densities during nighttime to the influx of flights from over the Atlantic in the morning, but there is no initial intention for the viewer to observe a specific state or find a certain trend.

![](https://i.ibb.co/nfmnrGb/Note-Sep-14-2021.jpg)


## tl3098: Evan Ting I Lu

1. Before: Task model is an abstract notion or set of notions that is self-evident, it’s a description that defines/contains below info: a goal or purpose (what), and the methods to achieve it (how). And I was thinking within a limited view such that I lost an important aspect: “why”.
After reading the paper, I think a task model should succinctly but comprehensively address three aspects: why, how, and what, using a set of components that can be categorized in several groups, each containing a concept of high-to-low level relationship. And such a task model should be able to be applied to any kind of tasks, regardless of domain and high/low level focus.


2. Prior works failed to address all three aspects mentioned by the author simultaneously, i.e., they failed to cover a comprehensive view from high (why/what) to lower level (how). The proposed Multi-level Task Typology succeeded in taking care of all three aspects by using a top-down approach: first defining the three aspects (thus setting a comprehensive range which covers all levels), and then derived a depth concept within each aspect. And then for each level it defines a set of behaviors and elements based on purpose and conditions. Eventually forming a system that is capable of modeling any tasks from simple to complex ones.

3. First of all, I am not sure if this implication is necessarily true. I think the paper provides a framework which can be used to systematically describe most interfaces, but it also says in Sec. 6.1 that future works include a closer examination to check if it covers a full set of abstract tasks, which implies the author acknowledged there might be some cases where the task model may fail to fully describe.
Let me assume the implication is correct. Then Yes to the first question. Despite that I think the author did not guarantee her task model to be applicable to every case, I think it can, i.e., I cannot devise a “task-less” interface given my understanding of the typology. For the extreme case, even if someone deliberately conceives a “task-less” interface, I can still argue that the task of this interface is “Null”. And it will still fall under the coverage of the three aspects defined by the paper: why, what, and how. Therefore, I think the proposed task model is comprehensive and there’s no “task-less” interface in this regard.

4. URL: https://owlpudding.github.io/GrowThatFood/index.html
    
For this question I am analyzing the data visualization final project: Who Eats the Food We Grow?
Let’s start with section (a), which is the “why” section. Here we are “consuming” information, and making a “presentation” from existing data to provide informative results to the audience. Then comes the “search” section. In this case, both “target” and “location” are known, so it’s “lookup” here. Next, we look at the “query’ section and found that the visualization summarizes our interested information across the world. Therefore, it’s “summarizing”.

Now, let’s look at section (b), which is the “How” section which addresses some of the techniques used in the task. First, the information is “encoded” in a colorized way. Then, we “select” certain criteria such as import/export and food categories. Next comes “Filter”, “Navigate”, and “Change”, which are very interaction-oriented, such as using a bar to select a year of data (Filter), mouse hovering to change the region highlight color and also display additional info (Navigate and Change). Finally, there’s also an “Arrange” element, since the information is arranged in a spatial way on a world map.

The final part is section (c), “What”. The input is data of years of food import/export record across a range of categories and countries. The main output is a colorized expression of the above info.

![](https://github.com/evantilu/HDI-Fall21/blob/main/HDI_0915.jpg)



## ahd2125, Alan
1. I would make an analogy to Marr's 3 levels of analysis for
information processing systems and describe a "task" at 3 different
levels: (a) a description of the high-level goal of the task (including
the available inputs and the desired outputs), (b) a description of the
intended algorithm for the task, (c) and a description of the
constraints to consider (e.g. computational constraints, physical
interaction constraints, time constraints, etc). Level (a) corresopnds
roughly to the authors' "what" and level (b) corresopnds roughly to the
"how", although the paper doesn't have a corresopnding level for the
implementation constraints, while I didn't initialally think about the higher-level "why" of the system.
2. My sense (without digging into the citations to fact-check things) is
that the authors' two main innovations are to have a *multi-level*
typology that defines both the "why", "how", and "what" at the same time
(unlike previous articles which only tackle a single level) and the
insistence on precisely defining the inputs/outputs of a task (so you
can chain subtasks together into larger tasks).
3. I'm not sure there are "task"-less interfaces (how would you design
an interface without some kind of use-case in mind?), but I do think
there are interfaces that are designed to fulfill many different tasks
at once. A Jupyter Notebook is a really good example -- it's certainly a
(very common) visualization interface for interactive exploration of
data, but it's also used heavily for both scripting/automation and for
publication/presentation of results. An IDE is another example, which is
used for both authoring of code, navigating + understanding an existing
codebase, and for metadata manipulation tasks (e.g. git history). OTOH,
one could argue that each of these interfaces actually has multiple
"sub-interfaces" that *are* designed for the specific tasks... so I
guess maybe it's just semantics?
4. For my example, I would use a Datadog dashboard used for debugging a
service (see https://www.datadoghq.com/product/platform/dashboards/ for
potential screenshots).

- Why? Consume (Explore) -> Search (Locate + Explore) -> Query (identify
  + summarize). Potentially Produce (annotation)
- What? Given a large set of system metrics + log messages from many
  servers, identify the "cause" of an outage / incident.
- How: Datadog has a lot of features, including:
  - Data Display: Encoding
  - Moving around to find the right dashboard: Navigate + Select
  - Navigating across time: Aggregate + Select + Filter
  - Crosslinking across dashboards: Arrange + Select

