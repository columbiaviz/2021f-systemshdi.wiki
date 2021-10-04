### Instructions

Use the following template and add your review at the bottom of the page.

```
## YOUR UNI: YOUR NAME

Summarize the problem and their technical approach towards recommendation. (1-3 sentences)

Let's assess the paper's evaluation.

* Describe why the eval was (or was not) appropriate for the paper's hypothesis
  and technique.
* Plan an extension to the experiments that would make the eval stronger.  
  Be specific,  For instance if you suggest "do a user study", describe the 
  experiment and task design!

Reflect on the 3 systems in A2, as well as ShowMe.  How do the differences in their
inputs reflect the underlying assumptions in these systems? 

What are the primary factors that affect the efficacy of a recommendation system?
Is there a way to model this? (1-3 sentences)
```


# Reviews

## zl2891: Charlotte

Q1. The main research problem of this paper is creating an intelligent system that produces graphics encodings, specifically small multiples graphics that effectively communicates information from data. To achieve the goal, they created user interface commands and defaults based on graphics best practices and underlying data structured in VizQL.

Q2.
1. The goal of the paper can be split into automatic presentation of multi-dimensional data and effective user experiences. I think the evaluation captures more of the second part of the goal because they analyzed the frequency and pattern in which people used this particular component of the visualization interface. However, even so, the specific role of the automatic presentation in the user experience cannot be pinpointed because of the limit of the log data (e.g. they don’t know at which stage the automatic presentation is used and whether the auto generated result is preferred over manual result.)
2. An extension of the experiments can be a user study that specifically focuses on exploring the usability of the automatic presentation tool to new users. Groups of users in the study can be split into a recommendation group and a non-recommendation group. Both of the groups can be assigned the task of exploring data implications from a particular dataset. The metrics used to assess the usability of the system can look at both the familiarity of the software(and its underlying visual concepts) as well as understanding of the dataset explored. Additionally, time used for creating a visualization can also be a metric. 

Q3. I would rank the input based on the expressiveness of the systems of the design space from the most expressive to least expressive as: Draco, Voyager, ShowMe, Lux. Draco expects inputs of not only desired fields of encoding(knowledge about visual encodings), but also assumes underlying knowledge of some best design practices. Voyager similarly requires some knowledge of visual encodings, when showMe automatically provides these encodings in the defaults (and alternatives). Lastly Lux, allows expressiveness in data manipulation, but not so much in visual encoding choices, thus not requiring much knowledge.

Q4. I think the primary factors that impact the efficacy of a recommendation system include the following:
1. user/audience: depending on the experience and goals of the user, the recommendation system might be taking different inputs and focusing on generating particular types of recommendations. Building a system that accommodates all users is also challenging.
2. expressiveness: restricting or relaxing the expressiveness of a recommendation system might change the usability of the system in that a more expressive system might be more useful for a user well versed in the visualization area when it might be a steep learning curve for new users.
3. adaptability: since recommendation systems also largely depend on the data structure of the underlying data, adapting to different concepts of data relations might also be helpful for a versatile system.
I think because the recommendation can be vastly different based on the user, modeling the efficacy of a system might still depend on user studies more.


## yt2448: YY Teng

**Summarize the problem and their technical approach towards recommendation.**

Visual automation is difficult because users have vague and evolving tasks during data analysis. Due to the open challenge for the system to infer vague user tasks, current systems support user search for graphic presentations; however, user experience is not yet addressed. 

The technical approach is a user interface that integrates commands and automated presentations, scaffolded upon the existing VizQL language. 

**Describe why the eval was (or was not) appropriate for the paper's hypothesis and technique.**

The paper initially hypothesized that ShowMe, interface integrated commands and automatic defaults, could support user search for graphic presentations while their data analysis tasks are vague and evolving. The evaluation did not directly respond to this question, because the quantitative data (the log) did not reveal user tasks. The informal feedback to some degree addressed the user task question, which finds that users did not primarily use ShowMe for exploratory data analysis, instead, for testing and training. It shows that users are using ShowMe in tasks other than the hypothesis intended. Therefore, evaluation on such usage does not directly answer the hypothesis. 

This research is conducted by Tableau for Tableau. There are unique advantages and disadvantages to its evaluation. The advantage is that the new interface gets deployed to their commercial product and gets to be evaluated in real-world fields by real users. The disadvantage is the lack of control and lack of detailed data during evaluation. As the authors already mentioned in the paper, there are a few issues on collecting detailed logs due to user data privacy issues. The evaluation could not reveal specific user tasks, and could not have a contextual understanding of why/how ShowMe is used in each case. 

**Plan an extension to the experiments that would make the eval stronger.**

Conduct a controlled user study. 

Recruitment: 20+ users, including both new and skilled users, as stated in the hypothesis.

Procedure:

1. Pre-study questionnaire to determine their data analysis background and experience with Tableau. 

2. Training task, for setting baseline data, and for basic training on the interface.

3. Study Tasks: Give participants data exploratory analysis tasks, for example, similar to our A2 assignment, “use aircraft bird strike database, find an interesting trend”.
To mitigate user expertise background confounder, we might need to have a few (3+) tasks that are different in database categories. This can be a within participant design. For each participant, they might be skilled in one type of database, but not another. 

4. Collect data on participant actions throughout their analysis. There are a few ways to do this: a) quantitative: record system input logs; b) quantitative: track eye movements on screen; c) qualitative: talk out loud their thoughts, specifically how their vague tasks evolve and why they choose each input. At least one quantitative and one qualitative measure are necessary for this study. 

5. Exit interview assesses how users find ShowMe useful. (qualitative)

6. Review data. Eliminate participants who did not follow study procedure correctly. For example, determine data unusable if a participant did not start the task with the instructed vague task and arrive at a solid finding. 

There are disadvantages to controlled user study - the task types are limited because they are designated by experiment design. However, they provide more detailed and relevant insights than field study. 

**Reflect on the 3 systems in A2, as well as ShowMe. How do the differences in their inputs reflect the underlying assumptions in these systems? What are the primary factors that affect the efficacy of a recommendation system? Is there a way to model this?**

Different user expertise and tasks determine their different input techniques. However, the inputs are always incomplete one way or the other. The underlying assumptions try to complement user inputs. Each of the 3 systems and ShowMe cater to either a type of user technique or user task, enabling the particular inputs, and make assumptions to automate the rest in order to generate data representations. 

The primary factors that affect the efficacy is the level of complementary between user inputs and system assumptions. If there is more gap between user inputs and system’s confidence in filling in assumptions, the output automated representation would be more variant and less likely to be useful. If there is less of a gap, the efficacy would be better. 

The model could, first, categorize user types by input techniques, task types, and system assumption categories; then, evaluate the percentage of user inputs + system assumption confidence. If the percentage is high, the efficacy is likely to be high.  

## sl4922: Su Li
- With the difficulty to understand the user's visual analysis task, Mackinlay et al. presents Show Me to address the need for automatic presentation of data for users of different skill levels in order to recommend views for users. Based on user selected Data and data types, Show Me would suggest list of different charts for the user to select and allow users to add more detail by changing Mark's shape, text, color and size.

- Given that the users of Tableau are paid business user, I find the evaluations are appropriate with spaces to improve

  1. Informal feedback provides useful information if the information can be extracted. Since the primary source of informal feedback is emails, it is hard to extract useful information at large scale. Therefore, the better way is to have a report system for users to report/give feedback. For example, previously a user would report "Show Me is not recommending the things I want" through email. In the report system, the user will be prompted to answer "is the system recommending the unrelated data? or is the chart type inappropriate? or is the mark type inappropriate? What is the chart/information you are looking for?" with options to choose. In this way, the collected data can be used to evaluate.

  2. Currently the user logs sample is very small, with a bias toward skilled users. There is currently no data showing Show Me is effective among new users. Tableau should collect logs from new users by (maybe, just my guess)distributing a free community version with higher privilege to collect user data. These data can be used to analyze in the same way as Mackinlay et al. did with the collected log in section 7.3.

- Show Me's input is user selected data type, and marks (through UI).

  Draco's input is data definition(data type, data size, aggregation) and query constraint.

  Voyager can have no input(related views) or user selected data (specified view).

  Show Me and Voyager both assume 1. user may not be experienced 2. users may not be very familiar with the data(Show me can start suggestions with one field and voyager can start without user input). They can be used to explore and find patterns in the data. Draco assumes the user is aware of the pattern and is looking for a proper presentation. Therefore Draco should be used for present.

- There are two primary factors: understanding of the task and understanding of the data. The former ensures the system knows the users' need and the latter ensures the recommendation based on the need is correct. Understanding of the task itself is hard since usually the user does not have a clear definition of the task when they start using the tool(Mackinlay et al. also mentioned it in the paper). Brehmer's multi-level typology can be used to model and classify the task. In terms of the data, data can be categorized into several different types. Mackinlay et al. ("categorical" and "quantitative") and Stolte et al.("nominal" and "quantitative") both use different classification for data and modeled graphs into different categories based on the input data type of the chart.

## sc4917: Samuel Coburn
The problem that this paper is addressing is that most data analysts do not have the ability to create meaningful data visualizations. The authors of the paper believe that data analysts should be spending more time analyzing their data rather than attempting to create a beautiful, well-designed graphic. To solve this problem, the authors provide an explanation of “Show Me”, commands within Tableau that allow novice and experienced analysts alike to create data visualizations with ease. 

The authors spend a majority of their time in the paper providing details about the functionality of the “Show Me” set of commands without doing much to address their own hypothesis of usability. Section 7 of the paper gives insight into who is using “Show Me” and how users feel about the command set from a high level; however, outside of mentioning positive informal feedback, the authors do not successfully provide evidence to support their claims that “Show Me” empowers users to make data visualizations easily.  

In order to address their hypothesis, I believe that the authors of this paper should have conducted a user study in which they were able to directly observe the use of the “Show Me” command set for both novice and experienced data analysts. To accomplish this user the study, the following steps should be taken: 

Gather both beginner and experienced data analysts in order to test the usability of the “Show Me” command set for both groups of users.
For experienced users, measure the time in which they could create a data visualization without using the “Show Me” commands. Using the same set of data, measure the time in which they could create a data visualization using the “Show Me” commands.
For inexperienced users, provide quick tutorials for simple data sets for both the “Show Me” command set and for the data visualization tool prior to the “Show Me” command set. Following the tutorials, measure the time in which the users can replicate the same data visualization for both methods. 
Gather feedback from the users to gauge their thoughts and experiences using the “Show Me” command set versus other existing data visualization tools. 

When comparing the systems and the users in which they are designed for, we can discern the different assumptions of the systems. Show Me’s use of defaults allows first-time users to create data visualizations with ease without the assumption that they have a full grasp of the tool. Its interface also allows for simple encoding of data, removing the assumption that the user knows exactly what they want from their dataset. The assumptions made by Voyager are the same in that regard. Since Draco utilizes SQL commands in order to generate its visualizations, the system assumes its user base has some sort of familiarity with SQL. The use of SQL also assumes that the users have at least an idea of their visualization before attempting to create a visualization. Because of the coding interface of Lux, the system assumes that the users know not only what they want from their dataset and visualizations but also how to use the system effectively in and of itself. 

Comparing and contrasting the recommendation systems used in this course, the primary factors that contribute to the efficacy of the system are the user experience, the knowledge of the user base, and the ability to quickly create visualizations. Out of all of these factors, we can model the ability to quickly create visualizations through user studies.

## cab2299: Ciaran Beckford

Analysts (both new and experienced) need to present data in a visually stimulating way that displays trends and other pertinent information but they may not know which graphical style will suit the data until they are presented with options. Ideally, the system should infer from the data and user needs exactly what the visual presentation should look like but the complexity of such a task is high, so the authors took a different approach towards system recommendation. They created new interfaces that allow the user to easily search for presentation styles that are backed by automatic system recommendations.  

The authors hypothesized that a new interface for helping analysts both new and skilled would help them save time and create more powerful visualizations. The authors acknowledged that finding users that would be willing to share their data analytics due to working on enterprise operations would be difficult. Nevertheless, in their evaluation study, they only found users that were considered to be “skilled” which ignores half of the user group of their hypothesis. 

I would suggest a more robust user study. Gather more users -- perhaps using power analysis to determine an optimal number of users. Conduct pre-experiment analysis of what percentage of Tableau users are considered “skilled” and what percentage of users are considered “new”. This will inform roughly what proportion of skilled and new users should be used for the study. Collect logs from the users over the period of a week monitoring their use of the system. The Show-Me interfaces should have logging detection for both the initial clicking open of the interface and successful completion of selecting a recommended visualization. This will allow for more nuanced data collection in terms of conversions and indicate whether or not there are any problems with the interface. The study will collect how many times skilled and unskilled users use the interface, how many times the defaults are selected, and the conversion rate for opening the interface. 

All four recommendation systems assume different users. For example, users of Lux need to be able to program in Python to have Lux recommend some visualizations. Whereas Voyager has a UI layout more similar to that of Tableau and does not require any user programming for the system to recommend visualizations. ShowMe by their user study tends to have more skilled users using their system possibly suggesting a high skill bar to use it. 

Many factors affect the efficacy of a recommendation system. The algorithm behind the system must be robust and rigorous enough to handle different types of datasets. The system needs to be able to identify ideal visualizations based on the data. Finally, a good system should have an optional tutorial so the user knows how to take advantage of the system and put the system in the right place to produce the best-suggested visualizations. A more precise efficacy could be calculated by doing an analysis on how many times the user selects the first recommended chart versus second and third, and so on. 

## hp2565: Haoran Pu

Q1: User experience veries drastically for users' proficiency of graphical fields: a functionality is unlikely to be used if the user is unsure about it. With those in mind, ShowMe tries to tackle this problem by incorporating an automatic graphic representation interface so that users are not overwhelmed by the choice of graphics while staying in the flow of data analysis.

Q2: There are at least two jarring aspects in the evaluation process:
 - The informal feedback observeriation is deviating from the hypothesis they claimed: the most positive feedback are mostly from the Tableau community where that feedback is more likely from those who are already proficient with Tableau. If this is the case, the claim in the informal feedback section can hardly justify the claim of user-friendly.
 - The data collection section is, although not directly wrong to hypothesis evaluation, risking the Tableau users' own privacy: they use anonymity and they cannot distinguish the person as the claim to assure readers that the subject's privacy is protected, while in reality there are multiple papers suggesting this is far below the optimal: anonymity data can still reveal certain users pattern and so making them susceptible to malicious attack.

Q3: In other to thoroughly validate that heuristics are making an impact, I would like to perform 40 users within experimental design where 40 individuals are under two category: expert and Tableau newe-incomers. During the experiment, they play with Tableau and record the corresponding measures described in 7.3. Then, with appropriate statistical test (ANOVA), at least we can argue at least the claim is validated with strong evidence rather than an informal assurance.

Q4: 

 - Draco: I believe the main difference here is Draco's main target is not for designing a recommendation (it's a byproduct of SVM) but rather specifying a formal language where input is the user's constraint and visual encoding so that the recommendation system is achievable via computation inference.
 - Data Voyager and Showme: Although the whole user experience is extremely close to Tableau (even interface-wise and input-wise), there are still differences where Showme's main focus is applying visualization as an effective communicative tool (using heuristics to support users to do so) while data Voyager has a higher focus on insight exploration and generation. (Sometimes the layout is messy but if one evaluates all the charts, there is high likelihood he or she can infer something)  
 - Lux: The data manipulation properties show it distinction clearly from the other product: such recommendation system is highly specialized in data exploration and feature engineering phase, which is highly essential for the final visualization and statistical analysis specialized by Voyager and Showme.

- Q5: Given recommendation is reasoning-based, I would say the following properties are some starting points:
 
 - Sustitubaility: is this something that the target audience can achieve without too much effort, if so the recommendation may not be useful.
 - Interpretability: given a recommendation, why it is recommended, and is it something that users want?
 - Customization: how to incorporate the recommendation to must audiences, given sometimes they have different needs.

## jat2164: Jeff Tao

**Summary**

The authors argue that data analysts do not necessarily know visualization best practices, and that existing chart selection mechanisms take the user too far out of their workflow. The main contribution of the Show Me paper is the ranking and default selection algorithm, which enables the user to quickly view *some* reasonable visualization of the data with minimal effort, along with an interface integration into Tableau to make these recommendations easily accessible to users. 

**Evaluation**

The authors opt for a passive study of existing users by collecting usage logs. In the present day, the power of this technique is that it gives real (non-artificial) usage information, potentially across a very large sample of the user base (many thousands or even millions of users). However, it seems that the collection on anonymized usage logs was less normalized in 2007, and the authors have to infer usage patterns from a mere 10 users. Furthermore, since the logs were explicitly requested from beta testers and active users identified by sales contacts, the usage logs skew heavily towards enthusiastic Tableau users.

The evaluation of the Show Me feature can be significantly extended without performing a user study by collecting more, better data. The two main areas that could be improved are to collect data from a much wider segment of users (preferably thousands) to get a better idea of if the observed trends hold with a larger sample, especially by including users of more usage and expertise levels; and to enrich the collected data so that less post-hoc inference has to be done. The authors don't have direct measures of some of their quantities of interest (e.g. is a particular log line for Show Me or Show Me Alternatives?) and some quantities are only studied in aggregate (e.g. the authors observe the correctness of Automatic Marks as simply the ratio of mark changes to shelf changes, ignoring scenarios where marks might be changed much later as the user modifies their analysis). The logs collected in the application could be more directly correlated with preceding actions to get a better picture of actual user behavior without having to try to guess at it later from the numbers.

**Reflection**

The four systems assume very different users. Draco takes a highly formalized constraint specification because its goal is to act as a store of visualization knowledge that undergirds other recommendation tools, not to be used directly by data analysts. Lux aims to be integrated into the data science notebook workflow, enabling rapid visualization feedback for cleaning and transformation tasks on data frames, so it uses a programmatic interface that wraps the `pandas` API. The "intent" API allows the user to fix the fields of interest to see how the same data changes across transformation steps. Voyager and Show Me are similar as both use a system of shelves and recommendations based on the current view configuration. Voyager is more exploratory, focusing on a "browsing" interaction whereas Show Me is for targeted analysis in which the user already has some sense of what fields they want to visualize. The breadth of use cases and interfaces in these recommendation systems highlights that visualization recommendation is not a task in its own right, but rather a component that enhances other task workflows.

**Efficacy**

Related to the above, one of the most important factors in a recommendation system is its interface and that interface's suitability towards the workflow that it is intended for. It would be inappropriate for someone doing exploratory data analysis to write ASP code. Another factor, highlighted in both the Show Me and Lux papers, is that more experienced users often seek deeper customization of recommendations to better integrate the recommendation algorithm into their workflow.

## hz2653: Hazel Zhu

Q1. The main problem of this paper is to design a system that improve the user experience of using systems of automatic presentation, especially when generating tables of views (small multiple displays). To solve this problem, Mackinlay et al. presents a series of user interface commands and defaults for both the experienced and the new users, taking advantage of VizQL language. 

Q2. The paper highlights user experience as one of the focuses of the research. In the evaluation, there are mainly two ways of evaluating whether ShowMe has been providing effective experiences for the users: the informal feedback and the user interface logs.
    - Informal feedback is gathered primarily through emails. However, this way of evaluating the user experience is based on the assumption that users who find ShowMe difficult to use will send a feedback, while it is reasonable to consider that such people, especially the new users, may simply give up using it when they have an unpleasant user experience. 
    - The user interface log is similarly biased towards the experienced users. The authors claims that with respect to the log data, “although the number os users is modest, the amount of data collected is considerable”, this statement implies that those users are mostly proficient and active Tableau users, and their experience cannot represent all users.
As such, I don’t think the evaluation in this paper is very effective in addressing its hypothesis.

As extension to the experiment would be to conduct a user study that involves both the new users and the experienced users. Participants can be given tasks that range from simple to difficult, and the time taken to finish each task with and without using commands in ShowMe and ShowMe alternatives can be recorded. The participants would also be given a post-study interview to report on their experience of using ShowMe - how it helps to solve the task, whether they find it easy or difficult to use, and how can it be possibly improved. 

Q3. Draco creates visualizations directly from SQL queries. Not only does it assume users to be familiar with SQL queries, but it also assumes that users know what they want to present as they have to express it with the queries constraints. Voyager is similar to ShowMe, which provides an interface that doesn’t require any technical knowledge. It allows users to change the fields of interest  and visual encodings very easily, so that they can both explore what they want to present and also present the information in a more subtle way. Lux assumes that users don’t focus on the visual encodings of the visualization, but rather on exploring data and observing new information: it allows high flexibility in processing the data, yet is rather restricted in permitting users to change the visual encodings. It also assumes its users to be familiar with python and pandas, which limits its target users to the programmers. 

Q4:
1. Robustness: whether the recommendation system can handle different types of datasets of varying sizes and dimensions 
2. Expressiveness: whether the visualization generated from the recommendation system allows user’s intent to be expressed clearly and completely 
3. Flexibility: whether the recommendation system can identify and adapt to different users’ needs 

## cc4651: Chuhui Chen

Q1: the paper introduces a recommendation system that builds good default visualization. The automation is based on the two properties:Automatic Marks and Fields. Automatic Marks based on the property of the data fields such as data type, data role and data interpretation. 

Q2: The evaluation is not appropriate for the hypothesis and technique. First of all, authors can only identify users by their user id. Which is not guaranteed to be a simple user. Multiple users might share the same computer, where a mix of new users and skilled users identified as one user. Authors claim Show Me is designed for both new users and skilled users; Yet, 

Interviewing tableau users seems a legit extension. Asking users the reason they choose to use or not user Show Me and Show Me Alternatives,how long they have been using Tableau, what features they usually use, and the purpose of using Show Me will strengthen the argument. If we can get a brief description of the datasets it would be even better. We can categorize the datasets and summarize user behavior in each category. 

Q3: Lux assumes users are familiar with pandas since the visualization is done on data-frame. Users are allowed to reprocess the data and see the result directly. Voyager has all possible setting in displayed, where users only need to drag the corresponding item to the fields. Show Me is more powerful since tableau incorporates it within its system. So not only giving suggestions, users are also free to manipulate the formula related to each column. Draco assumes visualization can be divided into several parts, So it uses constraints to categorize visualization.

Q4: A good recommendation should always work around the user's task and data. Based on the task and data, different char is preferred. For example, a line chart is preferred if there is a continuous relationship on a large set of data points over the bar chart. Considering the amount of task and datasets in the real world, a detailed classification on the datasets and user task will require a tremendous amount of data which I don't think is possible. 

## kg2949: Kevin Gao

Summarize the problem and their technical approach towards recommendation. (1-3 sentences)

The creators of Tableau note that the average analyst might have immense field knowledge of their subject, but typically technical analysts have very limited design knowledge, and as such often struggle to convey their message through visualizations. Show Me was created as the ‘holy grail’, an assistant that would help data analysts create visualizations with a focus on the viewer/consumer experience. Show Me is a mechanism that attempts to take the type of data the user inputs and creates visualizations based on a series of rules that are meant to embody ‘best practices’ for data visualization. 

Let's assess the paper's evaluation.

* Describe why the eval was (or was not) appropriate for the paper's hypothesis
  and technique.
* Plan an extension to the experiments that would make the eval stronger.  
  Be specific,  For instance if you suggest "do a user study", describe the 
  experiment and task design!

The paper’s hypothesis was that Show Me would be the ‘Holy Grail’ data visualization assistant which would use graphical encodings of data to effectively present information. The evaluation presented in the paper was threefold: firstly, they offer that ‘Show Me’ has survived the test of time and was often ‘highly reviewed’ by users. Secondarily, they created user interface logs, which they could access from a certain subsect of very active customers and v3.0 beta testers. Finally, they offer a code analysis that analyses a command that proxies ‘Show Me’ calls which seems to show that Show Me mark creation is often correct and is often used. 

Let us address each evaluation mechanism in order, while reminding ourselves that the goal of Show Me is to create a ‘visualization assistant that uses graphical encodings of data to effectively convey information’. The first mechanism (informal feedback) has two major flaws: Firstly, there is sampling bias, since these reviews are predicated on companies and individuals who want to do business with Tableau- they’re stuck with what they have. It’s likely that the sample of users who may have been so dissatisfied with Tableau that they stopped using the service may not have proffered feedback. Not to mention, ‘generally positive feedback’ is not exactly a fully ringing endorsement or a scientifically accepted measure of success. Additionally, it’s noted that the main uses of ‘Show Me’ as offered are for testing and training- notably missing is ‘production’ or creating new visualization. In this sense, that Show Me is apparently not used for actual visualization creation, Show Me is a failure. Looking at the second metric, the diagram is unexplained without clear description of what constitutes a use of ‘Show Me’, in addition to the obvious sampling bias issue of restricting the sample size to power users. Finally, the third metric (code analysis) seems to be promising but still doesn’t offer any data into ‘does Show Me effectively present information?’. Overall, the three metrics used here to evaluate the efficacy of ‘Show Me’ are generally either subject to sampling bias, lacking in scientific rigor, do not answer the posed hypothesis, or all three. 

To address these concerns, I would propose a blind study into the effectiveness of ‘Show Me’ in effectively communicating information to end users, as well as its ease of use. To do so, I would want to query users in two groups: one group of experienced Tableau users, and one group of people who have not experienced Tableau before. Both groups would be given a single dataset and a goal to describe (for example, perhaps we want a graph that relates the diet of a baseball player and the expected number of days missed due to injury, and we could offer a dataset that contains baseball player diets as well as days in the DL). Further, I would find a ‘consumer’ group of people who are unfamiliar with the data or question at hand, and have them evaluate the visualizations created by both groups of users, and ask them what message they felt the data conveyed. At the end of this experiment, we would have an idea of ‘is Show Me’ effective in helping a technical analyst (of both unfamiliar and familiar levels) convey information through visualization, and whether Tableau is effective or not in helping the typical analyst (without specialized knowledge of visualization techniques that a ‘experienced’ Tableau user would have) create visualizations to convey information. 

Reflect on the 3 systems in A2, as well as ShowMe.  How do the differences in their inputs reflect the underlying assumptions in these systems? 

Looking at the systems, we can likely make a divide of the systems into Draco/Voyager for more academically designed systems, and Tableau/Lux as commercial systems. We make this distinction as the case studies presented in Draco and Voyager were contrived, whereas Lux and Tableau are noted to be used in actual business environments. Draco seems to be in a category of its own, since its underlying assumptions are rather drastic compared to the other systems that we have studied: Draco assumes that the user is already familiar with the data and thus would be able to feed it the data type as well as the exact fields to visualize. Thus, its higher specificity of input is based on the assumption that the analyst is already quite familiar with the dataset in question. Looking at the other two systems and Show Me, they do not require any familiarity with the dataset to make visualizations. Thus they have a relatively lower degree of input required to make visualizations and can be used for EDA. The inputs used for Lux, Voyager and Tableau are just the raw dataset, as these systems are meant to be used as an assistant to find insights in data. Voyager is a system that is meant to help the analyst find insights in data but doesn’t offer much in terms of presentation value, so it has a relatively simple interface (as it would appear that no one but the analyst or related business groups are expected to see the raw Voyager outputs). Show Me however, is assumed to be used not only to find insights in the data but also to present the data, so it has a more consumer-based approach (showing visualizations according to best practices after the data fields are set), whereas Lux assumes the user is an analyst so it pulls visualizations based on what other analysts have created.  



What are the primary factors that affect the efficacy of a recommendation system?
Is there a way to model this? (1-3 sentences)
Looking at visualization recommendation systems specifically, I would argue that the effectiveness of a recommender system has two criteria: Firstly, it must help the analyst find meaningful insights in their data. Secondly, it must create visualizations that are effective in presenting information extant in the data. 


## cee2130: Carlos Eguiluz Rosas


**Problem and Technical Approach**


There's a sizable populous of data analysts that struggle with designing effective chart presentations, particularly with how to start the design process of translating an idea from pen to paper. Aware of this growing issue, the authors created graphical components/commands - namely "Automatic Marks", "Add to Sheet", "Show Me" and "Show Me Alternatives" - that aim to not only provide the users with an auto-generated selection of curated chart presentations and encodings but also highlight what types of material (i.e. measures and dimensions) are need to construct a desired presentation in an effort to teach them the steps in constructing views.


**Was the evaluation appropriate for hypothesis and technique?**


Appropriate:
- Testing the features within your company is a good step towards validating and improving the product before it gets released into production.
- Segmenting the test user population by skill level is good for analyzing how certain communities leverage a feature according to some metrics.
- Analyzing the users' activity logs to gain a better and deeper (aggregate) understanding of what the user constructs, how frequent, and any notable patterns


Inappropriate:
- A chunk of the evaluation dealt with analyzing user activity logs for activities that the authors had no control over and had no contextual knowledge of.
- Activity log only recorded activity pertaining to "very active" users and gives no additional information on the user's skill level.
- No study was conducted on the design + placement of the added features to the user interface. It's possible that these properties could've affected usage.


**Extension to make evaluation stronger**
- Controlled study where the users are tasked to explore, draw insights, and/or answer a given problem so that the activity log can be aligned to a specific set of tasks.
- Include participants from all skill levels and log their activity for better-segmented analysis
- Within the same experiment, reposition and/or redesign the features to test which feature design is best for users based on several KPIs (e.g. time, clicks, etc).


**System Reflection**
- Draco: Based on my experience with the official web editor, Draco assumes the user has an idea of which measures and dimensions to use along with their encodings and type as specified in the text output. Draco, to some degree, will take that information to output a set of varied charts.
- Voyager: Voyager initially assumes the user would like to explore a dataset or chart, which the user could've transformed beforehand or not. It then assumes the user would dig deeper into the chart by varying its representation and including additional fields and filters onto it.
- Lux: Lux assumes the user has or has yet to specify an intent (i.e. column field) worth exploring. With no intent, Lux will try its best to recommend chart presentations based on the fields and their datatypes; the goal being the user gets closer to specifying an intent. With one or more specified intents, Lux's recommendations become more curated.
- ShowMe: ShowMe assumes either the user wants to explore a chart presentation (or variation) based on the present subsetted and transformed data, or the user is unaware of how to create a presentation so it shows them the required measures and dimensions needed to do so.


**Primary factors affecting the efficacy of recommendation system**
- In my opinion, efficacy is primarily affected by the set of fields/inputs the user wishes to explore and the degree to which the user knows what they want to create/explore. The former's effect on efficacy could be modeled by seeing which fields leads to quicker and/or better visualizations. The latter's effect could be modeled if the user were given a general task of generating insights and interviewing the user on their design process.

## by2297: Ben Yang

The main problem introduced in the paper is that recommendation systems in visual data analysis haven't focused much on the user experience side of things. To solve this issue, Mackinlay et al. develops a set of UI commands integrated with Tableau called Show Me, which allows two key features: Automatic Marks & Add to Sheet, which combine into Show Me Alternatives. Automatics Marks offloads some of the decision process for getting the best columns for data analysis, and Add to Sheet helps generate the best views when adding multiple dimensions of data.

The evaluation is split into a couple of different sections: Informal Feedback, User Interface Logs, and Show Me Activity for Skilled Users. The Informal Feedback section was not very quantitative at all and simply gives some very brief anecdotal evidence. I think that this section should have been cut out entirely or expanded in great detail - including it seems to detract from the veracity of the paper. The next section talks about using Tableau Logs to get a sense of whether or not Show Me is being used effectively. Three paragraphs (more than half of the section) is used to describe how the logs were acquired privately, and the last fourth simply shows a small chart and describes some key insights from it. This last fourth could have been expanded to include a deeper user study, since a reader cannot get much information from this small chart. Instead of just broadly commenting on which sections of the chart belong to what users, data should be collected on how people perform data visualization tasks before and after Show Me is implemented into Tableau. The last section deals with Skilled Users interfacing with Show Me and gathers some quantitative data, discussing how often skilled users are now using Show Me and how good the Automatic Marks are predicting what skilled users actually need. This section is much better presented than the previous sections, since we have some quantitative analysis, but much more could have been done here. The authors could have gathered more log data and tried to analyze something similar for new Tableau users.

To get more precise information about how well Show Me does, the authors should conduct a detailed user study, preferably a randomzied control trial, regarding user experience before and after Show Me. The study should also be temporal - have unskilled users and skilled users use Tableau for some period of time, then take a break and start using the Show Me aspects of Tableau. Data should be gathered on how fast tasks can be completed after and before using Show Me Alternatives, how often commands from Show Me Alternative are used to generate freeform tasks / exploratory analysis, and also some small statements on qualitative experiences from the users. The tasks users are selected to do should also be broad in type from things like: "create a bar graph for this given data for these given columns" to free form tasks like "find an interesting fact about this data set." Doing so would allow the authors to get much more detailed information about the actual impact Show Me is having.

Draco takes in a bunch of query and encoding constraints, Lux takes in a given block of data as input, and Show Me and Voyager take in the entire database as input. With Draco's input type, we can see a clear difference between it and the other three recommendation systems - Draco offers only one singular visualization recommendation based on the data and query constraints. It is pretty linear in nature. Lux, on the other hand, is just given a section of a Pandas dataframe, as well as intent factors, and can generate a series of visualizations organizing the input data in a different way, while also specifically focusing on the intent inputs. It differs from Draco in producing more graphs since we do not have hard query constraints any more, and it differs from Voyager and Show Me since it does not have the full database. Voyager and Show Me on the other hand give generalized visualization recommendations - Voyager starts off by displaying some good visualizations for exploratory analysis and Show Me fills in some Automatic Marks and builds visualizations based off what is Added to Sheets. Since they are given the whole database as input, they start off by providing many visualizations, and narrow down as the user needs.

In my opinion, a recommendation system is good if it can quickly list recommendations, requires as little as programming as possible from users, can correctly tease out key insights from data, and gives good guiding principles and visualizations if a user does not currently know what task they are undertaking. Given the past few papers, using machine learning in recommendation systems seems like an obvious solution to tease out key insights / good visualizations for users based on what the data is structured like, but it was only mentioned briefly in this current Show Me paper. A good way to test a recommendation system for these aspects is to use a good randomized control user study.

## awy2108: Alex Yao

Show Me is a set of tools provided in Tableau which targets the user experience aspect of automatic presentation. The purpose of these tools is to accommodate varying skill levels by producing helpful automatic vis recommendations. These tools are the automatic marks, a command to add a single field to a view, and a pair of commands to automatically recommend vis options from a set of fields.

The evaluation was not very convincing in that most trials were based just on informal feedback and usage logs. The purpose of this paper is to target the user experience, but most of the evaluation is stating that their tool is modestly used by actual users, without investigating the how.

One experiment that could be done to make the evaluation stronger is an isolated study of Automatic Marks. Acquire a large set of test subjects who are considered “Skilled Users” perhaps by number of hours logged in Tableau. Have them generate graphs with marks, without using the automatic marks tool. Compare the results with the automatic results and determine how similar the automatic marks are to the skilled user visualizations.

One of the major defining differences I see in these systems is a “constructive” vs. “eliminative” approach to recommendations. On one hand, there are systems which rely on the user having knowledge of what they want to see (e.g. Draco). The user specifies constraints and desired encodings, and the tool constructs visualizations to optimally fulfill them. On the other hand, there are recommendation systems that take in data and decide what the user should want to see (e.g. ShowMe, Lux). These systems do not rely on user input on the desired visualization, and instead speculate directly on raw data what the correct vis should be.

Some primary factors affecting the efficacy of a recommendation system are:
Specificity of user input - Some recommendation systems like Draco require more in depth detailing of constraints, while others like ShowMe can just rely on dragging a set of fields into a function.
Recommendation output - How many plots are output? Are there multiple potential results given, or is there a single “optimal” recommendation?
Publishability - Does the recommendation aspect integrate into a larger vis system? Some standalone recommendation systems do not have complete functionality in the data vis process, and users may need to find more comprehensive tools after. 

## sc4294: Shelly Cheng 

**1. Summarize the problem and their technical approach towards recommendation.**

Few users have the skills to design effective graphical presentations of information, therefore, researchers designed Show Me, a visual analysis system that automatically presents data using the best practices of graphic design inside Tableau.


**2. Describe why the eval was (or was not) appropriate for the paper's hypothesis**
  **and technique.**

Since Tableau is a commercial product, a lot of data needed for effective user analysis is missing in the eval part due to privacy. 

**3. Plan an extension to the experiments that would make the eval stronger. Be specific,  For instance if you suggest "do a user study", describe the experiment and task design!**

Experiment

**4. Reflect on the 3 systems in A2, as well as ShowMe.  How do the differences in their inputs reflect the underlying assumptions in these systems?**

**5. What are the primary factors that affect the efficacy of a recommendation system? Is there a way to model this? (1-3 sentences)**

## ahd2125, Alan Du
The key idea behind this paper is to introduce a UI for automatically
suggesting plots in Tableau. The basic idea is to have a bunch of
high-level shortcuts where Tableau will try and automatically infer the
"right" thing to do (e.g. the user can add a variable to a sheet,
letting Tableau choose the right encoding variable, or they can look at
show alternative visualizations). The paper was definitely geared
towards the UI affordances and was pretty light on *how* the shortcuts
were actually implemented, but from what I gathered they exploit the
basically have a bunch of heuristics (e.g. "time should be on the X
axis") about how different type sof variables should be encoded and then
can automatically search trhough a bunch of options for "good"
visualizations that satisfy these heuristics.

- The qualitive impression of "this is a useful feature that customers
  pay for" was nice to report, but I found the UI logging a little
  unconvincing (although understandable given privacy limitations). 17
  users just isn't really that much, and so it's unclear whether hte
  conclusions (e.g. that "Automatic Marks" generally works but
  "AddToSheet" isnot being used much) generalize. Especially given how
  much of the paper was devoted "Add to Sheet" (and how I think a lot of
  Automatic Marks was actually in the original Polaris paper), the lack
  of attention on the lack of AddToSheet usage was strange.
- One obvious extension on the "Automatic Marks" analysis would be to
  try and dive and figure out *when* users are choosing to
  manually select marks instead (e.g. are there common failure where we
  can fix the heuristics?). This might be hard to parse from user logs
  alone (although it depends on how much  info is being logged), so I
  would probably do a laboratory experiment: make a special build of
  Tableau that includes tons of telemetry/logging and then recruit a
  bunch of analysts to analyze some data. I would probably also have a
  talk aloud, and with possible interruptions to ask the analyst to
  explain *why* they are choosing different marks whenever that happens.

Draco is very obviously meant for an expert user who has the time to
learn the ASP syntax and mental model to generate recommendations (or
more likely, a developer of some tool who can translate high-level user
intent into the constraints) or who has very specific/precise desires
(e.g. to encode complicated soft constraints), while ShowMe seems to be
for a more naive user who might have domain expertise but doesn't have
much knowledge about data visualization or plotting (as evidenced by its
super high-level functionality and inability to probe the internals).
Lux is similar to ShowMe -- it only let syou specify high-level things
(like "intentions" or filters) that don't provide a lot of precision.

Factors for the efficacy of recommendation systems:
- Input expressivity: how precisely can the user express their desires /
  goals to the system? How easy it this to do?
- Utility: are the recommendations that the system generally
  useful or are they totally wrong?
- Extensibility: can a user quickly iterate on the system's
  recommendations (e.g. either by refining their query or by jumping off
  and tweaking the system's recommendation themselves)?
