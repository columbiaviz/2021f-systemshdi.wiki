### Instructions

Today's reviews will focus on applying concepts from the reading.

```
## YOUR UNI: YOUR NAME

This survey presents the design space for visual event/sequence-data analytics.
Ponder and discuss ONE of the following

1. Pick one design point in the space (1+ "values" along each dimension) and describe
   a task that it is well-suited for.  Be as realistic as you can (who is the user,
   what is their motivation, what is the data exactly, how is it generated, 
   how does the design point help, etc).  Skimming one of the references in the paper
   can help.
2. Pick an event-data problem from the real world and identify 
   a design point that is applicable to the problem.  Describe the problem,
   and how the design point applies.
```

# Reviews

## sc4917 : Samuel Coburn

I am answering the first prompt for this paper review. The design dimensions I will discuss are sequence collection, modeling, chart-based visual representation, and emphasis. 

Both the sequence collection and modeling work well in the realm of natural language processing. Sequence collection is the basis of natural language processing in that inferences are made on a large corpus of textual data in order to solve a specific problem, whether it’s classification of the text or part-of-speech tagging the individual words within the sentences of a text. In order to properly accomplish these tasks, a large number of sequences (typically, sentences) must be available so that patterns can be derived and applied to unseen text. The large number of sequences it found in large datasets called corpuses, which hold data prepared for a specific task. For instance, the CONLL corpus is a dataset which is prepped for part-of-speech tagging or named entity recognition. Sequence modeling is the method in which natural language processing focused computer scientists accomplish their tasks. Retrieving and formatting the data from a corpus into numerical representations, models (neural networks, for example) are trained on a portion of dataset and then tested on the remaining portion of the dataset. 

As mentioned in the paper, chart-based visualizations can be used to depict the distribution of events in a sequence. One task in which chart-based visualizations are the preferable visualization for representing data distributions would be in a classroom setting. If a teacher wanted a visual representation of how well students did on their midterm exam, they would plot their grades using a chart-based visualization, most likely histograms. In this scenario, the teacher would take their students’ grades from their gradebook and organize their scores in a variety of methods. They could plot the students’ raw scores, they could place the scores into ranges of scores (like 80 – 85), or they could place the scores into columns based on their letter grades. Using this information, the teacher can gain an understanding of how well their students did on a particular assignment. Additionally, the students could learn of their place in the class amongst their peers on an assignment if the visualization was shared with the class. 

Returning to the subject of natural language processing, an applicable interaction with visualizations in that field would be with emphasis. As mentioned earlier in the review, one primary task of natural language processing is part-of-speech tagging, in which every word in the sentence is labeled with the correct part-of-speech used in the specific sentence. One method of determining the part-of-speech of a previously unseen sequence is called the Viterbi algorithm. The Viterbi algorithm utilizes the conditional probabilities of words in sequence and parts-of-speech in sequence in order to find the most probable tags for each word in a sentence. In order to find the highest probability part-of-speech tag for a given word, the probability of all possible part-of-speech tags are considered and computed for every word in a sequence. The visual representation of the Viterbi Algorithm is called the Viterbi trellis. Emphasis is an important interaction method in the Viterbi algorithm, as it should emphasize the most probable part of speech sequence in the entire trellis. Doing so, we can visualize how the part-of-speech tags for an entire sequence influence one another. For example, we can see an article (like “the”, or “a”) will most likely always be followed by a noun (“the boy” or “the cat”). 