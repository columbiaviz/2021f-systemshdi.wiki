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
