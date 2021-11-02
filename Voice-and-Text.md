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