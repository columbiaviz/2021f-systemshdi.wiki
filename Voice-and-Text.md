### Instructions



```
## YOUR UNI: YOUR NAME

Which paper did you read?

Why is this a problem worth solving? (1-3 sentences)

What makes the contributions unique as compared to prior work, 
and why is the problem difficult?

What is the strongest point of this paper?  The weakest?

Detailed review: go into more detail about the ideas, techniques,
strengths, weaknesses, and areas of improvement. (1-2 paragraphs) 

It helps to characterize interfaces by their task, underlying language (if any),
how the language maps to interactions, and its visual representation.   
Do so for the reading.

```


# Reviews

## hp2565 Haoran Pu

- I picked `Data Vocalization with CiceroDB`

- Q1: there are certain populations where visual is not an option for data interaction (e.g visual impaired). In such a case, an audio assistant data querying tool is the next sounding option.

- Q2: This paper targets specifically `query result to text` generations since all other modules (Text-to-Speech, Speech-to-Text, Text-to-Query) are studied with great depth. And this paper distinguishes itself from others by the design of a holistic approach to query generation based on prior query history, user belief, and current query result. This becomes a challenge since naively when the user interacts with the system more, the generated text/speech will become longer for the newer information which makes the output less practical when the speech is too long to be comprehended efficiently.

- Q3: Strong Points: I really appreciate the simple but yet strong introduction about a constraint-based optimization approach: it has strong interpretability (once there is an agreement on the measure of distance, then we can easily interpret the goodness in an orderly manner) and implementation can be straightforward (any optimization/learning algorithm) with strong results.

- Q3: Weak Points: there are at least two points that raised my suspicion
    - 1. Their implementation does not match their problem scope: currently, it only supports simple queries. However, when the user interacts with the system more, the query's complexity can grow and become no longer simple queries (such as nested SQL query). This means their experiment and user analysis cannot capture such common use patterns.
    - 2. The idea is the close the gap between the user's belief and the query's expected result. However, under the current specification, the query result is `query after Speech-to-Text`, which is a two-layer transformation and potentially lossy. With those in mind, current optimization may misinform users, especially the users who have limited ability to verify and validate, or the query becomes complex.

- Q4: For weak point 2, I am currently thinking of some verification approach to adjust the discrepancy between the user's expected output and translated query expected output: assuming the user has the schema knowledge after the query is generated, there is an interaction with the user for the confirmation: if the query is not expected, there are some either error-correction method or weighting methods so that the final query result to text output depends on the wrong query minimally.

- Q5: To its core, it has two distinct parts: natural language to query, and query result to text/speech. For the first interaction, we can easily observe the sequential dependency of natural language also shapes query with sequential adaptation. And for the second, it's not the language but rather the tasks' property (length of the information is limited) that shapes the interaction (text/speech) to be succinct while informative, which can be achieved by an optimization problem.

## sc4917 : Samuel Coburn

For this review, I read the paper on the CiceroDB database system. The paper introduces a database system called CiceroDB, a system which presents the results of queries on the database through audio. The design of this database system is meant to address queries where visual representations of the output are considered inadequate. The system also utilizes the audio nature of its query outputs in order to optimize the performance of the database. The problem of vocal interaction with a database is worth solving since it can promote a wide spread interaction of users and databases, as mentioned in the paper with systems like Alexa or Siri.

The paper describes the differences and challenges of working with voice output as compared to visual output. The author cues us into the specifics of working on a voice output database, saying how voice outputs offer less control to the user, are fleeting in their delivery (ie, a user can possibly miss the output), and are delivered gradually rather than instantaneously like an image. 

One strong aspect of the paper is the novelty of the approach in addressing the aforementioned challenges. The CiceroDB database system capitalizes on the gradual delivery of the vocal output in order to optimize the database during delivery. Additionally, CiceroDB returns high level vocal outputs for query results, rather than providing specifics. One weak aspect of the paper is its relatively weak related works section. The related work fails to point to any specific similar work in the field. Since the paper was published in 2019, it seems doubtful that there would not be other experiments that overlap in some fashion. 

CiceroDB is a database system that is built around the use of vocal output when processing queries. There are a few challenges that are specific to creating a database that is focused solely on the use of vocal outputs. Firstly, the delivery of the vocal outputs is considered gradual, meaning the information is provided throughout the delivery of the vocalized sentence rather than being presented instantaneously as is done through visualizations. Additionally, the use of vocalized outputs means that the user has less control over the query outputs than they would when presented with a visual. This coincides with the final challenge of vocalized query outputs: the output is considered fleeting since the user can miss what the database said, or they have to rely on their memory in order to interpret the result of the query. CiceroDB attempts to reconcile these challenges by providing high-level query results to the users. Doing so should allow the users to commit the results of their queries to memory rather than having to memorize the intricate details of more robust query results. CiceroDB takes advantage of the use of high level query results in order to optimize the performance of the database. The system restricts which data it can process at once depending on the query given by the user. Additionally, the system processes the results while it is returning them; for instance, in a two sentence query result, the second sentence is being processed during the delivery of the first sentence. This approach in particular is said to drastically improve the performance of the database system. 

The overall task of CiceroDB is to provide high level query results to users through an auditory delivery method. The underlying language of the system is SQL, as the vocal inputs of the user are directly translated into SQL queries (alternatively, the user can plainly type in SQL queries to the system). CiceroDB lacks a visual representation; it’s the whole point of the database system. Rather than providing visual representations of the provided queries, CiceroDB provides high level query results through voice.

## cee2130: Carlos Eguiluz Rosas

**Paper:** CiceroDB

**Problem Worth Solving:**
Visually-impaired data users (e.g. analysts, scientists) cannot discern visual outputs when analyzing data, so the idea of using auditory output as a means of communicating analysis makes the process and field more accessible. At the same time, there’s a consumer shift towards using speech-based interfaces (e.g. Amazon Alexa) that not only answers data-related questions with low latency but also summarize key takeaways in a digestible manner. 

**Unique Contributions & Difficulty:**

Unlike other database systems that support analysis of smaller data sets, CiceroDB supports that of large data sets and summarizes query results within voice descriptions (i.e. sentences) generated in an efficient manner. Regarding the latter, traditional query results are generally fully outputted meaning that the level of detail is high and there is a lot of information to tell. However, given the fact that audio outputs are temporal in nature, fully outputted query results are discouraged. CiceroDB, on the other hand, evaluates the query partially, focusing on the meaningful components to the user so that the voice description is well balanced (i.e. holistically evaluated). The difficulty of the contribution is balancing query output and voice descriptions to assure low-latent, concise, and meaningful insight. 

**Strongest Point:** The “Design Consideration” section is well constructed to inform us about the differences in how users interpret vocal versus visual outputs and why there’s a need for better speech-based interfaces. 

**Weakest Point:** The part about how the system determines the user’s inference as a means of shortening the output is not well explained. (How does it work?)

**Detailed Review:**

The idea of deriving fast, yet natural voice descriptions that involve querying large datasets is valuable not only to the everyday consumer purchasing voice interfaces to answer their everyday questions but also to the research community that aims to make data analysis more accessible while maintaining the complexity of the query. The paper proposes a system that, with the help of their vocalization processing pipeline, can do all that as shown by their preliminary results. As opposed to outputting full query results via voice descriptions, this paper looks at the best way to summarize such results and communicate them best via voice descriptions. By investigating the differences in how users interpret vocal versus visual outputs, the author is able to create a system that’s curated for user accessibility and acceptance. 

Despite the pleasant results, the paper leaves many questions on the table, such as its mechanism for determining the user’s inference and inner workings of the vocalization processing pipeline. Regarding the former, there’s no explanation for how it works which leads me to question how the system determines prior knowledge and context. Regarding the latter, I believe there should be some explanation on how the vocal descriptions were generated, coupled with the query samples, and planned out so that the system can assure low-latent concise vocal descriptions. Overall, I think this paper is pretty interesting and could be improved with more explanations of the points mentioned above. 


**Characterization:**
- Task #1: Translate a voice input into an OLAP-related query using a speech-to-query mechanism so that the system can determine what kind of data to output. 
- Task #2: Using the query, generate a voice description that contains the query results within a well-written and summarized sentence that gives the system time to process any remaining queries via the vocalization processing pipeline.
- Task #3: With the results on hand, voice it via a text-to-speech mechanism.  
- No visual representation, but rather audio representation in the form of sentence(s) that summaries the query results best for the user given their previous queries and understanding of human-audio interpretation. 
- Underlying language + mapping: English (speech to text) -> SQL -> English (text to speech)

## cab2299: Ciaran Beckford

Q1: I read the “Data Vocalization with CiceroDB” paper.

Q2: Data vocalization is an attempt towards more inclusive data analytic systems as they allow for blind researchers to listen to the system deliver reports on the data trends which they would not be able to do with the dominant data visualization systems of today. Inclusivity aside, it also targets a different type of data presentation that is both impactful but fleeting. Vocalization systems are becoming more and more popular every year like Siri and Amazon Alexa. 

Q3: Data vocalization is a relatively nascent field, so there are not too many systems that already exist, and the ones that do focus/assume smaller datasets whereas CiceroDB is designed for larger data sets. The paper mentions that although data vocalization research is rather limited, natural language text generation for data has been extensively studied. However, CiceroDB even varies from these systems as it takes into account query processing and not just generation. The lack of prior research certainly makes this problem more difficult. 

Q4: The strongest point of the paper was the query processing and audio generation. The system would sample the audio sentence by sentence and instead of waiting for all of the input to be processed, the system would generate its voiced output while still processing the input in the background. The weakest point of the paper was the description of the user study. It was not very detailed what exactly CiceroDB was being compared against in their Amazon Turk study. 

Q5:
The CiceroDB is a novel data vocalization system that works on large datasets. Limited prior work in the field has vocal interaction systems that work only on smaller data sets. CiceroDB focuses primarily on the query processing and vocalization aspects of the system. The input is largely abstracted away using Google’s Text-to-Speech or keyboard input to enter the query. The system relies on caching (using the user’s history) and the underlying system to quickly process a sequence of SQL commands. The system instead of separating this processing and voice generation steps into two parts treats it as one problem. They call this a holistic approach to vocalization. Doing this together allows it to both process and generate speech at the same time so that the speech results are ready when they are needed. I found this aspect of the system particularly interesting. The system in evaluating the text fragments that the voiced output may produce, also considers the user and their beliefs. If it thinks something is obvious to the user and not worth talking about, it will have a lower score in its evaluation tree. Nevertheless, it still wants to balance finding new information/trends for the user and not straying too far from the user’s own held beliefs about the dataset. The weakest part of the paper was the evaluative section. The system was evaluated against prior systems in an Amazon Turk study, but not much attention was given to this section in the paper. 


Q6: 
Task: 1) Take in voiced input using Google’s Text-to-Speech or have the user type in the query 2) Sample the query result from system processing or cache 3) Evaluate quality of speech samples and pick which samples to choose 4) produce summary and simple Text-to-Speech results. 

Underlying language: CiceroDB defines its own language for representing its “holistic vocalization” techniques. The language takes in a query, q, a result R(q), a history of previous queries, h, a thresholding speech length, L, and three functions that target the speech search space, user beliefs, and distance. The system using this language minimizes the distance between the initial query result and the user’s belief. This minimization results in the vocalization efforts of the system. 
## cc4651:Chuhui Chen
I read the CiceroDB paper.

Q1. This paper provides vocalization as an alternative option other than visualization to increase the expressiveness of query results . This approach is particularly useful for people with vision impairment.

Q2. Compare to prior work, CiceroDB uses a sampling technique that provides an approximate vocalization of the result to increase the efficiency. The difficulty of the issue is to make a compromise between accuracy and latency. It is hard to determine a universal standard of acceptance due to the variety of tasks which users want to perform. 

Q3. Strong point.  The paper states the limitations of vocalization query which legitimize why approximation is good enough. 	
Q3. Weakness. The way authors design the experiment does not demonstrate Cicerone's performance on processing speech as input. 

Q4. Unfortunately, there is an unsolvable weakness in a vocalization query system like CiceroDB due to the expressiveness of the query. A query may be expressed in countless ways with different word choice, syntactic, etc. As complexity increases, how to capture the semantic from audio becomes a key issue. I believe this is the reason why authors directly execute queries in the experiment rather than vocalize the question. The speech to query part is not well demonstrated. 

Q5. There are 3 tasks CiceroDB aims to perform. 1.take a query as input in text or in speech. 2. Gather query results. 3.vocalize the query result. 

## sl4922: Su Li

1. Data Vocalization with CiceroDB

2. It aims to address the cases where visual output of large data set is either impossible or undesirable while most of the research are focused on visual output. (Blind users, voice assistant, like Alexa)

3. Prior work in Data vocalization focused on extracting information from small dataset and this work focuses on supporting large data set. This problem is difficult due to the nature of vocalization. Vocal output delivery is gradual and the persistency is fleeting, which means that if a the analysis is not summarized, the user will not work efficiently with voice. (Especially given the user's short-term is limited and might not be able to hold all the voice input. Users cannot pause the input to comprehend since the system has the control.) 


4. Strong point: The paper did a detailed comparison between visualization/vocalization and followed up with the implications. The comparison helps reader to understand the difference and the implications draws the outline for the design. They work together to show the user the problems, the opportunities.
Weak point: Length of a speech is a set constant. The length of analysis can vary due to many things, including the data source and the complexity of the result. This length should be dynamic.

5. Continuing with the length of a speech, there are several factors effecting the users' best suitable vocal input length:
- data source. In some extreme case, a variable can have 5 words count. If the total length is set to 10, then there is very limited space for the information to be passed through.
- the level of query. A high level summary of 20 words and a detailed stats of a query result of 20 words are not of the same difficulty to memorize/comprehend.
- user's familiarity of the topic. If a user is less familiar with the topic, the acceptable length might be shorter since it takes the user more effort to comprehend.
Therefore, similar to the approach Trummer takes with the search space, the length of a speech should be adjusted either based on the above factors or based on user feedback(eg. increase the length if the user does not ask to repeat. decrease the length if the user asked to repeat) 


6. Task: many tasks, excluding enjoy, present, produce. (eg. look up information, identify a pattern)
- Example case:
  User: How is the weather today? (Task: summarize)

  System: High will be 70 degree and low will be 60 degree.(speech to query->sampler(sql to Postgres)->update evaluator-> planner select-> generator generate voice output.)

  User: Will the weather reach 65 in the morning? (Task: look up information)

  System: It will reach 67 degree in the morning. (speech to query->sampler(read from buffer since this query does not need new data compared to the previous query)->update evaluator-> planner select-> generator generate voice output.)


## hz2653: Hazel Zhu

Paper: CiceroDB

Why is this a problem worth solving? (1-3 sentences)

This is a problem worth solving because data visualization are exclusive for sighted users, while unsighted users are not able to access the data presented in visualizations. Therefore, looking into the area of data vocalization increases the accessibility of data. Additionally, even for sighted users, having the option to have queries being vocalized can help them explore data from large dataset as data vocalization produces high level descriptions of the query results.



What makes the contributions unique as compared to prior work, and why is the problem difficult?

The contributions of CiceroDB are unique because:
1. It targets at analyzing large datasets;
2. It supports holistic vocalization by having specialized processing strategies for voice answering;
while prior work on data vocalization is either limited by the amount of data they can process or the type of data they can process (time-series data).

The problem is difficult because data vocalization is very different from data visualization: voice output is fleeting and is revealed gradually, and people’s short term memory is limited. Therefore, it is important to have a constraint on the length of the voice output to ensure that the output can be perceived by the users in an effective way. However, selecting the most valuable information to present can be difficult. 



Strongest point: the paper presents its design considerations clearly.  It highlights the distinctions between voice output and visual output, and presents design implications that stem from the unique characteristics of voice output. This lays the assumptions and their justifications for the later part of the paper, making the readers well-informed.

Weakest point: the user study involved in this research can be implemented with more details - having AMT workers prefer one vocalization method may not necessarily indicate that this method is able to represent query results in a more effective way. 

Areas of Improvement: aside from the aforementioned weakest point about the user study,  I feel that this paper could have gone into more technical details about how each of its component in the pipeline is constructed. For example, how the generator generates candidate speech fragments and how evaluator makes the update, etc. Currently, the paper only presents a high-level overview of the pipeline, which is hard for readers to evaluate whether it is indeed trustworthy. 



It helps to characterize interfaces by their task, underlying language (if any), how the language maps to interactions, and its visual representation.   Do so for the reading.

The task of CiceroDB is to first convert natural language voice input into SQL queries, and then generate high-level summary of query results in the form of voice output. 


## sc4294: Shelly Cheng

Q1: NL4DV paper

Q2: 

The paper proposed NL4DV, a natural language interface (NLI) for visualization, which has great promises for visual data analysis. 

Q3:

Besides implementing GUI and rendering views, current visualization system developers must also implement an NLP module to interpret queries. Especially for developers without NLP experience, this task is non-trivial, requiring significant time and effort in learning and development.

Q4: 

Strongest point: the paper presented a new NLI system for visualization. The system itself is the largest contribution to the field.

Weakest point: the system uses data values to infer attribute types, which might result in errors and requires developers to use other helper functions to overwrite the error. 

Q5：

The paper points out the difficulties for visualization developers who may not have a strong NLP background and presented NL4DV as the solution. Currenlty, the system doesn't seem to be automatic enough and doesn't support using custom NLP models for attribute and task inference. Hopefully, those will be included in the future development of the model.

Q7：

NL4DV uses NLP techniques to convert the natural languages to "attributes," “task," and "visualizations."


## awy2108: Alex Yao

Paper: NL4DV

The fundamental problem addressed by this paper is using natural language to generate visualizations. We discussed many different visualization specification languages in the past, such as VisQL and Vega-lite. However, many people are accustomed to asking questions about data in English and the process of learning a visualization language takes extensive effort. This paper allows users to ask visualization queries in plain English and generate appropriate visualizations.

NL4DV can be seen as a generalization of previous projects which focused specifically on one type of visualization or one type of language input. DataTone is one example of an NLI visualization system that specifically determines ambiguity within NLP queries to create interaction widgets. Another example is Eviza, a project by Tableau to provide natural language commands to Tableau. NL4DV noticed that all these systems use the same workflow: analyze the data for keywords -> analyze NLP queries -> match tags to visualization specifications. As such, they construct a system which can support many different NLI systems including DataTone.

Strongest Point: The generalizability is very nice, although not the authors admit it is not fully developed. It should be possible to switch out NLP modules so more advanced users can provide more modern NLP techniques and plug in different visualization specs. They provide a very nice example of their system applied in a Jupyter Notebook.

Weakest Point: Scalability. The authors attach their system to a single table of relatively small size, since the NLP module needs to index every single unique data word as a potential “tag” from natural language. Additionally, it only supports single table interactions. Data may be split across multiple tables in a relational system that need to be joined. 

The target audience for NL4DV is visualization developers who are not well versed in NLP techniques. NL4DV users can use default NLP modules to generate visualizations of single table data from natural language. For example, a user may ask “Create a plot of acceleration over time” and the module will generate a Vega-lite spec of a scatter plot of the data over time. The system is shown to apply in many different scenarios such as Jupyter notebooks and generating D3 specs. Because the project spans the entire workflow and seeks to be generalizable, it uses fairly simple techniques in each section. The actual NLP modules are not considered state of the art anymore (although admittedly NLP as a field advances extremely quickly), and there is some “hard-coding” in the sense that each visualization task must be explicitly encoded and matched for. One of the major weaknesses is that they specify in the introduction this idea of queries that lack attributes, tasks, and visualizations. For example, someone might ask “visualize rating and budget.” This is not addressed in the actual experiments and it seems the system as of now cannot handle this behavior.

NL4DV does not exactly fit the “task” and “language” mapping because it provides a system for performing all sorts of tasks and languages. It uses English as the visualization language, then presents the necessary NLP techniques required to extract tasks and attributes to create visualizations. It is essentially a translation mechanism from English to Vega-lite.


## kg2949: Kevin Gao

Which paper did you read?

Data Vocalization with CiceroDB by Immanuel Tremmer

Why is this a problem worth solving? (1-3 sentences)

There exists a section of the population that is unable to use visual query tools. The example given were those without sight (as in a literally blind person), although other examples could be in situations where there are those with weak sight and those who need to avoid using computer screens (for instance, this writer when he once started bleeding from both eyes after rupturing a number of blood vessels behind his eyes). 

What makes the contributions unique as compared to prior work, 
and why is the problem difficult?

The unique contribution as stated by the paper is the first contribution of an auditory query system that uses an audio output medium. It’s stated that previous works have not output query results in an auditory format, where they auditory output of CiceroDB is unique. 

What is the strongest point of this paper?  The weakest?

I feel that the strongest point of the paper lies in its relative strength in clearly defining the auditory channel as well as the unique characteristics that an auditory encoding/result needs to follow (noting that since time is an essential feature in all auditory data, then encoding must take advantage of relatively limited human short-term memory. 

On the other hand, I feel that there were some weaknesses in defining how to limit the data to only short-term memory, as well as no mention of Weber’s law for auditory perception, of which there exists some degree of research and may be germane to the task of CiceroDB. Additionally, while it does agree with their stated objective that query results using CiceroDB need to e compact to fit into the auditory response process loop, it seems that the language and functionality of CiceroDB is quite limited. 

Detailed review: go into more detail about the ideas, techniques,
strengths, weaknesses, and areas of improvement. (1-2 paragraphs) 

CiceroDB is an interesting database system in that it’s designed as a database system that operates purely off of auditory loops, using audio for both input and output. The stated use-case (for usage by people who are unable to use traditional visual database systems) is unique compared to everything we’ve seen so far, and I personally found it useful to note some of their observations regarding aspects of the human auditory experience and how it informed their product design. The purely auditory usage loop seems like it could be useful for EDA and basic analysis of data. 

Nitpicking over their stated assumptions a bit however, I would like to contest their assertion that auditory data essentially requires a temporal element and requires short-term memory. Instead of returning results in complete sentences, they ignore other ways that one could encode data within an auditory context, such as by holding a single note and changing its pitch, distortion/gain or variance. While there is still some temporal element (in that the human must hear the noises for a few moments to understand), it should be noted that it should then be possible to convert real datasets into a sort of auditory soundscape. This seems possible, since according to Weber’s law humans can perceive changes and patterns in data if the stimuli is edited proportionally to the amount of current stimuli (Harrison et al, Ressink et al). In that way, one could possible visualize a line chart by variations in pitch, a bit like a legato guitar solo or a violin performance. This may sound ridiculous to the sighted among us, but given the different sensory ecosystem of the visually challenged, it stands to reason that one might be able to expand CiceroDB or such visual data into the auditory realm. 

It helps to characterize interfaces by their task, underlying language (if any),
how the language maps to interactions, and its visual representation.   
Do so for the reading.

The task for this interface seems to be located firmly within the ‘discover’ task in the Munzer typology, or possibly ‘enjoy’ (never mind my personal complaints about how ‘enjoy’ is just a catch-all for things that don’t fit into other components of the Munzer typology). The amount of exploration possible however is a bit constrained by the limited expressiveness of CiceroDB. The underlying language is a subset of SQL expressions that CiceroDB supports, converting human language (presumably English) into a series of SQL queries to result summary data on the underlying dataset. There exists some NLP system that follows Monte-Carlo tree search based on auditory input, that converts spoken word input into SQL statements, which is then processed by CiceroDB and summary (spoken word) output is returned. Since CiceroDB is purely auditory, there is no ‘visual’ representation, although auditory representation show relatively simple query structure, such as ‘there is a 20% increase in the annual income in area X’, or ‘the average mid-career salary is 50k’. 


## jat2164: Jeff Tao

**Paper**: CiceroDB

**Problem Worthiness**

It is not always possible for a user to interface with visual output, either because the user is visually impaired or is in a situation in which they are not looking at a screen. However, alternatives to visual output are under-studied in the database literature, especially in the case of large datasets and large query results.

**Contributions & Problem Difficulty**

Prior work on non-visual query output assumes that the result set is small enough to be read out tuple-at-a-time in its entirety. However, this paper is focusing on the use case of vocalized output for queries over large data sets that may have large result sets. Due to the low rate of information transfer via vocalization, and the way that users interpret vocalizations (have to listen to and process every word, limited working memory), vocal output must focus on high-level features. CiceroDB's main contribution is its recognition that the low rate of output (on the order of multiple seconds per fact read aloud) and focus on high-level details gives opportunities for optimizations that would not otherwise be possible. By integrating tightly with the query planner, CiceroDB is able to avoid doing work that will not contribute to the final high-level summary, while computing operations in a pipelined fashion to minimize initial response latency and avoid gaps between sentences.

**Strong and Weak Points**

The strongest point of this paper is its identification of the peculiarities of voice output. This is a design framework that can generalize beyond the scope of the CiceroDB system and apply more broadly to any voice output system. Furthermore, CiceroDB motivates the need to integrate vocalization output with query planning and execution due to the unique restrictions on detail and latency that vocalized output imposes.

The weakest point of this paper is the user model. CiceroDB relies on a user model as a core component of its distance function when searching the space of possible vocalizations. Without a correct model of the user, CiceroDB may produce outputs that are confusing to the user. The system does not have any provision for feedback from the user. Instead, the user model makes assumptions about what the user can infer from the preceding output and what the user is likely to infer when told a certain fact. A natural behavior when having an analytical conversation with someone is to say "wait, can you explain that again?"

**Detailed Review**

CiceroDB models vocalized query output as a search problem, taking into account the current query, query & result history of the current session, length of candidate vocalized outputs, and a model of a user's current belief about the results. Its goal is to find a next vocalization that best minimizes the distance between the user's belief and the true result while staying under a configured vocalization length threshold.

CiceroDB integrates vocalization output with query planning and execution. When processing the results for a query, the query planner avoids generating fine details that will not be vocalized. Furthermore, the query engine pipelines output, processing results for the next sentence while the current sentence is still being spoken, to avoid gaps between sentences while avoiding a long initial response latency from pre-generating the full results before responding.

**Task, Language, Interaction**

CiceroDB's task is to convey query results to a user, specifically in responding to queries when a user is not able to view visual output on a display. A user either inputs SQL directly or uses an auxiliary voice-to-SQL interface. Ultimately, CiceroDB is operating on a SQL query. The language of the overall system is (history, current query) ⇒ next vocalization. Interaction with the system evolves as the user issues more queries and the session history expands.


## yt2448: YY Teng
 
**Data Vocalization with CiceroDB**
 
**Why is this a problem worth solving?**
1. There are needs in applications, both in enabling blind-accessible data analysis and in voice assistive data query when the user might be preoccupied visually. 

2. Vocalization, compared to visualization, offers a different set of display properties: gradual, fleeting and system control. 

3. Vocalization of large data queries is hard.
 
**What makes the contributions unique as compared to prior work, and why is the problem difficult?**

Compared to prior work, this focus on large query results, optimized processing, and summarized voice output. Vocalization of large queries requires a high level summary rather than display of tuple level information. Based on different use cases, it is hard for the system to automate the level of details, what data to process, how to process them efficiently, and how to summarize for output. 
 

**Strong point:** 

Section 3 problem model successfully translates real-world motivations into an abstract but concrete query model. The complex relationship between user assumptions, query, query history, dataset, length limit, and summarized output are well captured and very useful in guiding the system design in the following section. 


**Weak point:** 

Details of the 4 sub-components. The paper does not go deep into how the languages of 4 sub-components look and work. I suspect they might be inspired by prior works in NLP, data performance, data recommendation research. If so, the authors should explicitly present what they borrow from prior work, how they are being used and combined, and what are the steps forward.  Some mentions in the Related Works section, but I would like to learn more about the implementation in Section 4 the system overview. 
 
**It helps to characterize interfaces by their task, underlying language (if any), how the language maps to interactions, and its visual representation. Do so for the reading.**

Task: summarize partial dataset on a high level with user exploratory assumptions, in a threshold of processing time and output length. 

Language: SQL + 4 sub-components. The sub-components translate natural language input to queries, select data retrievals, decide processing sequence and granularity, and generate natural language word outputs. The components together create a holistic system process that combines data processing and vocalization. 

Interaction & Representation: Sampler and Generator are the two sub-components responsible for interaction and representation. User’s input keywords decide what data Sampler retrieves from underlying database, and Generator also uses these keywords and query results to assemble voice outputs. System assumes that user exploratory analysis starts from high level aggregation, then gradually makes filter or comparison queries. With this assumption, the Evaluator and Planner can optimize memory buffer and process performance. 

