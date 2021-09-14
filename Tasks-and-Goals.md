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

1. Without prior knowledge, I believed the important characteristics are modeling a pipeline of tasks to minimize executing effort. After reading the paper, I realized that is a completely different topic, and here we are referring categorization of tasks disentangled from specialized background knowledge, as well as specifying those actions in a logical flow.

2. For tasks disentanglement, this technique applies a set of abstract taxonomy to describe people's interaction with data. And for logical flow, the author embeds the logical sequence "why, how, what" to chain those events.

3. No. "task-less" interface might be a generic data visualization tool where users can specify the abstract flow the grammar, and then the placeholder needed specific dataset visualization is generated.

4. [The Environmental Impact of Bitcoin](https://carbon-implication.uc.r.appspot.com/) Here I believe there are actually two stages going on: **data exploration** and **the actual visualization work**. For data exploration, the intent (why) is to find/generate the columns of interest as well as insights generation, via standard data transformation techniques such as select, filter, and aggregate. And once columns and insights, the user will like to perform a lookup action, then encode and rearrange the features with written narratives to make the comparison between BitCoin environmental impact and others. Here is the diagram showing the process.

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
## cc4651: Chuhui Chen
1. User’s intention and methodology are crucial in a task model. Before reading this paper, the task is merely an instrument that leads the user toward the final goal. I never thought a task has such complex characteristics where can be described so differently such as low-level characterization and high-level characterization. 
2. Authors introduce an architecture that demonstrates both “how”, and “why” at the same time whereas prior works often represent only either one of them. They also argue that local dependency is more useful than a sequential or cynical model which assumes global dependency where it might be inapplicable.
3. a task-less interface might exist depending on the degree of specificity. We may say a general visualization tool such as Matplotlib to be an interface without a specific task since it merely plots any given input without background knowledge.
4. Q4
     https://observablehq.com/d/bb382d50701a2bf4
     This project exam the existence of the positive correlation between Spotify steam and the TikTok trend of songs. The main visualization is a curve plot where Spotify stream is the Y-axis and Time is X-axis. The data are classified as Trending on TikTok, not Trending on TikTok, and No TikTok. There are two separate tasks. First, users pick a range of time at their interest(default from Jan/2019 to Jan/2020). The output of this task will then feed into the visualization task which displays data in two methods. 1. a curve plot where the user can see the correlation directly 2. after selecting a specific time, Top 20 Spotify Songs and TikTok Audio data is displayed as a spreadsheet.
![](https://github.com/CC613/HDI-Images/blob/main/review1.png)
