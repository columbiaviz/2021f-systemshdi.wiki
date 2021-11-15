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

## zl2891: Charlotte Li
One task I can think of that can benefit from the design taxonomy of event sequence is utilizing phone location data in tracking social networks (can be used for covid transmission prediction etc.) The users in this case would be scholars or government officials trying to understand the spread of infectious disease, and the motivation for this task would be to predict and prevent such a transmission. The data here would be phone location data collected and reported by mobile app companies along with covid test results and possibly other biological information. This data can be generated through self-reporting or mandatory reporting of covid test results and collecting and selling location is common among mobile app companies. 

The design point I would pick for this task is (sequence collection, sequence inference, (Hierarchy visualization, matrix visualization), (filter/query, emphasis), prediction and recommendation). I am picking these values for these dimensions because
1. Sequence collection would represent individual phone location information, and this is necessary for analyzing movements and social networks.
2. Sequence inference would capture our task of trying to synthesize some understanding for making a prediction based on the observed data in event sequences.
3. Hierarchical visualization would be helpful for identifying clusters of network and source of such networks whereas matrix visualization may help identify sizes of gatherings. 
4. Filter and query would help identify particular timeframes and locations of transmission whereas emphasis would help identify individuals who are possibly infected.
5. Lastly predictions and recommendations are the final task of the visualization because the ultimate goal is to predict possible transmissions given the current interactions and diagnosis. 

## cc4651: Chuhui Chen
One most common task investor do is to gather historical data to predict future value or explain financial phenomenal. For instance, financial anlysist still use daily trading records to develop new factor that help them predicting future stock price or volatility.
There are certain characters we can capitalize for our design. 
1) The data is always a segment of temporal. We don't need trading information from the 80's to predict next weeks market. That makes subsequence is the most suitable for our task.  Sequence collection may also be useful if we need cross sectional data. 
2) Financial data often influenced by unpredictable factor such as human psychology. To make more accurate prediction, we have to take those uncertainty into account which makes sequence modeling seems more sensible.
3) As mentioned in 1, we are dealing with temporal data, timeline-based visualization is only viable option.
4) scaling and emphasizing are two important interactions. Data may be very large because the time unit may be in millisecond. Allow user zoom in for more detail inspection is crucial. When those analysts try to persuade the manager who actually make the decision on actual investment, they should be highlight the key pattern they found.
5) prediction and recommendation is the visual task we want to perform because we want to predict future price change in order to make a profit.

## jat2164: Jeff Tao

When investigating a live-site incident as an on-call engineer (OCE), your main goal is to restore availability as soon as possible. To do so, you typically first need to determine what the problem is, the scope of the problem, and the probable root cause.

1. Is this problem affecting just one server, one database group, or a whole region?
2. Is it affecting all of the users in those deployment tiers, or only some of them? Is there some common characteristic between the affected users?
3. Was this alert raised by passive (real user) monitoring, or active (synthetic) probes?
4. Was it caused by a build rollout? A feature flag change? A customer migration?

This is one of the primary reasons for continuously collecting production error logs, feature flag change logs, and performance metrics, all of which take the form of time series event data. Furthermore, the OCE is typically under high pressure to restore availability, so we can't expect them to pull textual logs from production machines and analyze them one-by-one. As such, the site reliability teams build visualization dashboards that allow on call engineers to quickly assess problem scope and cause.

To this end, we typically use Chart-based visualizations, as they answer questions that an OCE cares about right now, such as how many servers/database groups are affected, and how quickly the alert-triggering metric grew over time. The slope of the chart over time may give a clue about what kind of change to the system precipitated an incident: a sharp increase in error rates indicates a feature flag change, whereas a steadier increase may be deployment-related. We are typically looking at the granularity of individual events. Due to the sheer scale of the number of events collected, performing analysis on sequences is typically difficult.

Filtering is the most vital interaction, and the OCE will typically spend the first few minutes of an incident slicing recent availability data along deployment boundary lines (machines, database groups, datacenters, regions) and user groups (consumer vs. enterprise, affected tenants). If only one company is affected, maybe their IT department made a change. Being able to query the log collection system with these kinds of questions on-demand is essential to determining problem scope. To this end, the logging system typically performs continuous pre-aggregation: nobody can afford to wait 30 minutes for a multi-terabyte log scatter/gather operation when thousands of customers are affected.

In terms of Visual Analysis tasks, we typically must settle for Summarization. Metric and event summaries are easy for the SRE teams to write dashboards for, since the dimensions, relevant aggregation types (usually count and 99th percentile), and groupings are known a priori. An interface that helped automate the process of Causality Analysis would be a big help, since the OCE could look at what the system thinks is the root cause without having to investigate manually, but as far as I'm aware there aren't currently any production systems that offer this.

## Su Li: sl4922

Problem: In computer networks, a GET request at application layer is eventually split into several packets and being transferred between client and the server(routers in between). In TCP protocol, to ensure packets are not lost, packet is identified with a sequence number and upon receiving the packet with sequence number, the receiver will send an ACK(acknowledgement) packet with a ACK number to the sender to acknowledge receiving the sequence. In the event of losing packets, the sender will send new packets. The task can be to summarize the overall packet delivery status and to detect the server/client behaving weird. Tools like Wireshark provide limited visualization to link related packets. However, it cannot support either one of the tasks^. 

In this case:
1. Event is receiving a packet and a subsequence is a pair of packet and its ACK packet. A sequence contains all the packets and ACK packets sent/received to complete one GET request. 
2. Pattern discovery and sequence inference are the techniques. Pattern discovery can be used to find client/servers with high lost packet rate and sequence inference can be used to track the packets across a request. 
3. Sankey-based visualization would be helpful for sequence inference since it provides an overview of transitions between packets and ACK.
4. Scaling/zoom out is helpful for pattern discovery and aggregation can be used to aggregate Acked packets together. Then it would easier to locate and track unAcked packets.
