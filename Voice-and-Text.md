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
 

