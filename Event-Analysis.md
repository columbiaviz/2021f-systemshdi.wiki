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

## kg2949: Kevin Gao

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

This response is written as a response to the first prompt, that is, picking a design point in space and considering tasks that each point/technique is well suited for. For the purposes of this response, we will be considering Sequence, Pattern Discovery, Timeline, and Segmentation.  

Sequences are typically good for when one tries to find patterns within their data, especially when looking at temporal data and making predictions. Sequences can be described as a series of observed events that occur in which both the event and order of the event are germane to the question at hand. Some examples of sequences might be the observed ‘closing up’ of the bid-ask spread that occurs in US Treasury trading whenever the BA spread goes beyond half a basis point, an individual feeling ‘full’ after eating a large meal, or a consumer purchasing an item after being subjected to a massive barrage of advertisement (or the consumer developing a very negative image of the company in response to the perceived irritations). I think that sequence-based data scales are most useful when not only the actual event itself is considered important, but also the order of events is important or germane to the question at hand. One example might be if I were an advertiser, I might want to see how effective my advertisements are after various types of TV shows, to see which shows are most effective as a call to action for my product, and then perhaps study additional features related to that show.  

Pattern discovery is related to sequences because repeated patterns in sequences can help find generalizations within the data. Relating to our example above, perhaps one can discover a repeated pattern in that ‘after an individual undergoes a romantic breakup, they order excessive numbers of buffalo chicken wings’. Such a pattern might be discovered from a number of sequences by analyzing events that suggest a breakup may have occurred (a sudden spike in plays of Mayday’s ‘Cheers’ music video for instance), and finding patterns in the sequence of events after this event occurred: perhaps in the next 50 page actions taken after viewing ‘Cheers’ an individual orders tissues quite frequently, or orders fifty fried chicken wings as a way to cope. Such patterns may be of use when one is not exactly interested in every exact ‘sequence’ that occurs, but wants to know the general trajectory of events after a ‘inciting event’ that may occur. This could be useful again for advertisers, who (according to Professor Schulzrinne), ‘live by stereotypes’. If a pattern or statistically significant portion of users exhibit the behavior of ordering chicken wings after listening to Mayday is observed to occur, then maybe Jollibees or KFC should advertise in the slots immediately after said music video is played.  

A timeline is useful because most events occur in some sense of temporal order (since we as human beings are only able to move forward in time, if someone has discovered a method to move in order directions along the dimension of time please let me know). By analyzing sequences in temporal order, one has an idea of which events lead to which events and can thus act accordingly. Additionally, a timeline can give the analyst an idea of ‘how’ temporally related these events are and can help possibly disentangle noisy events in the sequence from the actual interesting or motivated events. Additionally, a timeline can inform the user about the exact order in which a sequence occurs and offer a suggestion as to how it events are processed by the end subject of the analysis- for example, an analyst could construct the timeline into ordering chicken wings. They could find that the average user watched a music video first, sent a text message on messenger to someone else, and then clicked on a link to buy pickles. Finally they ordered chicken wings. But if we can identify that among several users (going back to pattern discernment) they all had quickly entangled events but had a common relation of watching a music video, then we know that the only relevant information is watching a music video which then led to an order for chicken wings. Such timelines are also important to advertisers, since it lets advertisers know when and how to target their advertisements to get maximal business.  

Finally, we consider Segmentation. Segmentation is the splitting up of a sequence of events into smaller sub-events. This allows the analyst to zoom into a smaller sequence of events and possibly discern more subsequences and subevents that lead to the patterns observed in the larger sequence/macro event. This might be done by doing additional analysis into an already identified sequence to see what subsequences form that macro-sequence, and what patterns might occur in the subsequence. This might be important when trying to find different macro-patterns or find macropatterns that might not be apparent in the larger sequences- for example, a subssequence analysis of ‘Cheers’ might show ‘individual is sad when they consider a happy married life that is contradictory to suspected breakup’ and the subsequences ‘dating, happy marriage, family, retirement’. These might be related to a macro-sequence tied to a music video later for ‘Bittersweet Memories’, with a common sequence somewhere in there about ‘happier times’, and one might possibly end up with a sequence beyond just Mayday -> buy chicken wings into ‘breakup related events’ -> ‘buy chicken wings’, and that might be useful for other business intelligence operations.  

As a final somewhat comedic aside, who wants chicken wings now? 


## sc4294: Shelly Cheng

This survey presents the design space for visual event/sequence-data analytics.
Ponder and discuss ONE of the following

1. Pick one design point in the space (1+ "values" along each dimension) and describe a task that it is well-suited for.  Be as realistic as you can (who is the user, what is their motivation, what is the data exactly, how is it generated, how does the design point help, etc).  Skimming one of the references in the paper can help.


One design point in the space I can think of is how to analyze logs, which is time-series-based data. Many commercial software companies such as Splunk and Datadog build their business model around this pain point. 
* Users: DevOps team in other businesses
* Data: millions of megabytes of machine-level data generated
* Generations: during daily tech operations
* The design point helps understand the different stages in completing this task. Initially, those time-series data have to be indexed for users to understand those tasks, and the task is to identify logs related to different tasks and sequence them according. Therefore, we also have to use "pattern discovery" and "time-line based" visual representation. Ultimately, the goal is to find relevant logs when there's a problem inside the system. 



## by2297: Ben Yang

An important task for fiction writers that could be helped with data visualization is creating a compelling plot for a given section of their story. It is useful to create timelines to organize one's thoughts around what exactly happened to what characters and maintain track of various subplots in the story. Creating timelines also allows users to build a good understanding of the causality between different events and create compelling motivations for characters. Students can also benefit from timelines to quickly learn about any given section of the story. The data is usually acquired through manual input from the author (though it can be automated using natural language processing tasks).

Timelines are usually presented at the sequence level for the data scale dimension, though maintaining some level of zooming is also important for usability. For example, a writer may want to zoom in on the events for a specific chapter from the timeline perspective or zoom out to see the timelines for multiple characters in their story.

Pattern-discovery is the most likely technique to be used in the second dimension in the paper for writers. In the particular case of maintaining coherent subplot structure with events as nodes, being able to discover coherent patterns of events for different characters is useful.

In terms of the visual representation dimensions, the task of organizing fictional events does not make sense for chart-based  matrix-based visualizations (unless the matrix itself had a dimension relating to time, with the other dimensions relating to characters, though at that point you'd be better of using a timeline anyway). Sankey-based visualizations could work, since you can represent characters as nodes, and events as edges, if you're considering your story from a more character-focused perspective. Lastly, timelines are obviously appropriate for this type of task.

For dimension 4, interaction technique, editing is the most important, with aggregation and scaling, alignment, emphasis and filter/query, and segmentation being the relative order of importance for the rest of the design points in decreasing order. Writing and worldbuilding requires a lot of editing and is the most useful functionality for that writers are seeking when looking for planning resources. Aggregation are scaling are close neighbors of editing - these can be used to merge interesting concepts from two different events happening at the same point in time to different characters, and either merging the space or spreading the events apart. Alignment, filter/query, and emphasis are used as good reminder tools for writers to make sure important story beats are remembered. Segmentation doesn't really make sense for this task, since timelines are always continuous.

## cee2130: Carlos Eguiluz Rosas

Problem: In the realm of video games, discrimination and harassment of all kinds (e.g. race, gender, age) occur frequently in text- and voice-based chat rooms. These incidents of negative behavior have existed since inception of chat rooms, have taken multiple forms (e.g. spamming chat room with negative/useless information that prevents gamers from doing task), and continue to proliferate to the point where many gamers have stopped playing all together to avoid being (repeated) victims. To mediate the problem, game developers and designers (GDD) have implemented in-game features to prevent the spread of such negative behavior (e.g. mute button for single/multiple gamers, removing “all” slash-command) however that doesn’t stop the bad gamers from committing more heinous acts to other players. In order to solve this problem, GDD must consider a variety of methods for identifying trends in negative behavior, predicting true bad-gamers from false-bad gamers (e.g. an annoyed/frustrated gamer may not be a discriminator or harasser), and “prescribe” the proper sentencing as punishment for their acts.  Using the Data-Scale Dimension, we can split the required information into the following levels of granularity:
- Event: Analyzing the individual event (e.g. chat dialogue) with the goal of identifying the impacted gamers and the type of discrimination and/or harassment committed so that the proper punishment is placed given its magnitude.
- (Sub)sequences: If a variety of events occurred during the span of an entire game (e.g. winning streak becomes losing streak), identifying which ones show negative behavior is important to the GDD.
- Sequence Collection: Given the fact the the bad gamers may have committed the same act in other rounds/games where their event was under or not reported, analyzing the entire collection would provide GDD with an overview of the heinous activity.
- Pattern Discovery: If it happens that the bad gamers specifically targets one or multiple subsets of the player population (e.g. female gamers), then this discovery can help GDD prevent the bad gamers from putting them in the same game/chat-lobby. 
- Sequence Inference: In order to enact the punishment, GDD must concluding that the bad player is indeed a true-menace to the gaming community based on their historical activity and give them a score for the amount of time in which they will not be allowed to rejoin the game.
- Sequence Modeling: Given bad gamer A, GDD could use their data to build a model for preventing and punishing bad gamers B, C, D etc.


## yt2448: YY Teng

Response to Prompt 1. 

In order to evaluate how well the different functionalities in a software product meet user needs, quantitative user researchers usually need to analyse how users behave when using the software, and to gain insights from the collective user logs over time. The user is a quantitative user researcher working for a company which develops software applications. Their motivation is to understand how users are using the current software products, and to understand which functionalities in the software meet or do not meet user needs. The data is usage logs from billions of users since the product launch or over a set period of time, collected by the company and anonymized for internal analysis. The data is generated from billions of users clicking on the software app’s User Interface when they access different functionalities, so the data is clickstream data. The task is to summarize all users’ log data over time, discover patterns or anomalies.  
 
Data Scale: Sequence Collection - Because the data comes from multiple billions of users and from their use of different functionalities over a variety of use cases and times, sequence collection helps create groups of individual sequences, by functionalities, or use cases, or user population, or time of the day, etc. The grouped sequence collection can help visually summarize the data and reveal patterns. 
 
Analysis Technique: Pattern Discovery - After the billions of user logs are grouped for the purpose of analyzing a particular functionality, pattern discovery mines for frequent patterns to uncover common subsequences in the sequence collection. The pattern may discover that users are clicking through the same functionality in the evenings using a different sequence than they do in the mornings.
 
Visual Representation: Timeline-based - Visualizing data summaries on a timeline can aid pattern discovery on the temporal sequence. The timeline scale can be granular or aggregated, in order to reveal patterns in singular use cases or over a product season of the year/ or years.
 
Interaction Technique: Filter / Query - After sequence collection of large quantities of data, filter is helpful to narrow down or zoom in a certain group of sequences, or a particular time period to conduct pattern discovery.  Aggregate -  Due to the billions of users, multiple functionalities and use cases, aggregate is helpful to merge sequences using a similar metric in order to visualize them on a scalable timeline representation. 
 
Analysis Task: Summarization - With the data grouped as sequence collection, the data are still enormous to visualize. As mentioned above, aggregate and timeline-based scalable visual representation help to access a summarized view of the data, which in turn helps to support pattern discovery. Above design dimensions together participate in the analysis task of summarization. 

## cab2299 : Ciaran Beckford

Task: Analyzing a user’s Fantasy Football actions.
User: Fantasy Football player.
Motivation: Fantasy Football is a zero-sum game with winners and losers. The actions taken by a user can impact who is crowned the winner at the end of the NFL season. The season starts with an initial draft of players that the user adds to their roster. However, as the season progresses, the user may want to switch, add, drop, and trade players based on their performances. Event-based data analytics can help analyze and summarize the actions of the league at the end of the season.
Data Generation: Every action that the user takes is logged on the app that the user uses for their Fantasy Football season. Some of these actions are even public to the rest of the competing users such as player adds, drops, and trade requests. 
Dimension 1 — Data Scales: This design space can help the users look back at the season and track the actions took by everyone in the league — especially helpful for understanding the actions that the winner took and the actions that the last placed user took.

Event: The actions that the user can perform. The user can: request a trade, submit waiver claim for a player, add player to their roster, drop player from their roster, add player to Injury Reserve, move player from bench to active lineup, move player from active lineup to the bench.

Subsequence: The subsequence of events could be the actions taken by the user from the beginning of the Fantasy Football week (Tuesday) to the start of the first game (Thursday).

Sequence: The subsequence of events could be all of the actions taken by the user from the beginning of the Fantasy Football week (Tuesday) to the end of the Fantasy Football week (Monday). 

Sequence Collection: The collection of sequences could be the total history of events from every week of Fantasy Football.

 