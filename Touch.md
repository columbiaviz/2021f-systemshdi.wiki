### Instructions


```
## YOUR UNI: YOUR NAME

What is this paper solving and to what extent is this a problem worth solving? (1-3 sentences)

What makes the contributions unique as compared to prior work, 
and why is the problem difficult?

What is the strongest point of this paper?  The weakest?

What are unique characteristics of touch modalities?
(consider them in general, beyond the specific paper)

How could they be exemplified or improved upon beyond what you
have seen/experienced so far?

```

# Reviews

## sc4917 : Samuel Coburn

The paper is attempting to translate the traditional method of database interaction of a mouse and keyboard to a gesture-based touch interface. The idea of the problem is that the users should have the same capabilities of the traditional method of relational database interaction as they would with a traditional modality. The problem is worth solving because of how common touch based interfaces are in today’s modern technological landscape. 

I think the strongest portion of the paper are the possible benefits of the gesture-based (specifically the touch-based) aspect of the system. Having the users directly manipulate the data can possibly lead to better interpretations and understanding of the data (for novice users) as compared to other modalities. Additionally, a touch-based modality lends itself well to data exploration as compared to traditional modalities of keyboard input as users can quickly maneuver through and manipulate data and visualize the results of their changes at a relatively quick pace. The weakest aspect of the paper, besides implying Google Glass and Xbox Kinect were the future of data interaction (2013 really was a different time), is the argument for a gesture-based vocabulary to implement database operations. While gestures for certain operations like rearrange are intuitive and match the functionality of the operation, other gestures are less obvious for certain operations. Because of the amount of operations supported in the provided gesture vocabulary, I think it would be confusing to understand what operations were available and how to do them, especially from memory.  

Like with spreadsheet modalities, I think giving the user direct manipulation of the data is a unique characteristic of a touch-based modality when compared to all possible options. As I mentioned earlier, I think touch-based modalities also lend themselves to data exploration since users can quite literally access data with the tap of their finger. 

One aspect which can be improved upon is the use of gestures as the primary mode of interaction with touch-based interfaces. As I mentioned earlier, I think that having all of the functionality in a touch-based database interface be restricted purely to gestures would harm the user experience and interfere with the benefits of touch-based modalities if the gestures were unintuitive or complicated to perform. To fix this problem, I think that designers should focus on which elements of traditional modalities for database interactions would translate well to a touch-based interface without having to resort to a purely gesture-based interface. For instance, the gesture system used for the update operation described in the paper frankly seems like a nightmare. Rather than the update gesture, it would be preferable to have the user simply touch a cell / the data in question in the database and update it via an on-screen keyboard.

## sl4922: Su Li

1. This paper proposed a query interface to support gesture input. The problem is worth solving since the  number of devices that uses gestures as input (some are exclusively) is increasing every year and therefore, which brings a need for natural user interaction with data. 

2. The current gestural user interfaces are domain-specific with pre-defined mappings between gesture and action per application. However, is it impossible to predefine this mapping in the case of ad-hoc, open-domain querying since there is infinite actions. If the query type were to be selected by the user first, followed by the parameters, it will go against the idea of direct manipulability. Such ^ approach also assumes the user is familiar with the data and query.

3. Strong: The example walkthrough is really detailed and clear. It connects the ideas Nandi et al. mentioned in the previous paragraphs together and explains the case well. The walkthrough also helps the reader to comprehend the terms and ideas Nandi et al. mentioned. Weak: The usability and learnability of "JOIN" on VQB and GQ are very close while the Discoverability between them are off by a lot. It would be helpful if Nandi et al. briefly explains it or have a simple screenshot of VQB to help the reader to understand.

4. Interaction is continuous. Therefore, either the users expect to see the intermediate result or the interface will merge the tokenized input and requires users to explicitly hit a "submit" button.(not from the paper)
- typing/handwriting on the touchpad is an extremely expensive operation, therefore, 
	- can't create/update data
	- filter can only be made with exact values/ values that are available

5. Many current gestures overload with the original "Zoom in/out" gesture. The ability to zoom in and out is important in visualization as well. The gesture query system should take the existing system-wide queries into consideration.


## hp2565 Haoran Pu

 - given the bloom of mobile devices, there is a shift of interest in data interaction from keyboard input interfaces into gesture-based input interfaces. Given a relational database, interaction is one of the key problems in data interaction, the paper is trying to design an interface of relational database query via touch screen.

 - The uniqueness of this paper is that most prior papers were mostly focused on keyboard base interaction, which makes this paper inherently unique as the first one discussing this issue. And for this topic, one obvious challenge is the fact that gesture manipulation is a feedback-based interaction where users provide gestures, which generates intermediate output to provide the assistance for the next gesture. This is drastically different from the query-result schema with no intermediate support.

 - My strong point is actually the content of the paper itself: the gestures they proposed are indeed seemed natural, even after long years when mobile device interaction becomes consolidated, and it is quite refreshing that, at the beginning of mobile device(2013), the paper proposed a mature and natural set of gestures to process the relational operations. However, I personally believe the paper still kind of skips one challenging problem: complex relational queries which has multiple intermediates states (subqueries). As an interface can only display the query once at a time (based on their mention in the experiment), I am quite unsure if they addressed this challenge.

 - I believe there are at least three aspects
    - Low information density but intuitive. Using a string is much more informational efficient to represent a table than using an actual rectangle to represent a table. On the other hand, the strong contextual information (such as position, grouping) makes the interaction more intuitive.
    - Human-errors: it is inevitable that users make wrong gestures(as we all do for the cell phone), which means there shall be some natural and effective measures on error correction or error prevention.
    - Low information capacity: the touch-screen can only be certain large or otherwise the screen is impractical to human's hand, compared with much larger displays. In addition to the first point, touch-based interaction requires more attention for succinct information display.

- I still believe when they refer to gesture-based interaction, the device is at least large enough to display a few tablets with reasonable resolution such as iPad. Given the proliferation of small touch screen devices such as cell phones, I am quite interested to see how the gesture-based query method behaves under such strong constraints.

## kg2949: Kevin Gao

What is this paper solving and to what extent is this a problem worth solving? (1-3 sentences)

This paper proposes a system for users to make database queries through touch and gestures. This is relevant because of the recent adoption and increase in the prevalence of touch-based modalities on the market and how humans interact with them (read: increase in the usage of tablets and other such touch-based devices). This problem is possibly worth solving if more companies were to change their work structures to enable touch-based modalities for professional development (coding and database work using touch based systems), but as tablets are normally either used in industrial contexts, for customer interaction and for entertainment. So if something like ‘ipad-DB’ becomes more common, I could see this being useful but in the present term I’m not sure how useful such a tool is other than for Munzer’s ‘entertainment’ purposes. 

What makes the contributions unique as compared to prior work, 
and why is the problem difficult?

The unique aspect of touch-based modality (as described in this paper) and their unique contribution is that their touch-based query system is the first one to build a full query ecosystem instead of translating touch-based queries into separate SQL queries. This problem is difficult because instead of performing a direct mapping, designers of this system need to build a new query/relational algebra that map and account for database algebra instead of simply providing a wrapper over extant database query systems. 

What is the strongest point of this paper?  The weakest?

The strongest point of the paper (and main thrust of the paper) is to create a new database query system that is built on touch and gesture-based modalities as an alternative to the current mouse-and-keyboard and text-based interfaces currently used for database queries. In their envisioned world where touch-based interfaces become the dominant human-computer interface, then such a system would likely be very useful. 

I think this paper has two major flaws however. The first flaw is arguably a question regarding current market dynamics. As it stands, keyboard and mouse is still the dominant form of human-computer interaction in the business environment. While such a touch interface might be usable, this makes the assumption that companies are changing their business intelligence and business-creation interfaces to use such touch-based interfaces, instead of the current Excel-and-Powerpoint platform. As it stands, most touch-based systems are either customer facing (imagine ordering from the Kiosk at a McDonalds), or else are used for entertainment purposes. Touch-based modalities have yet to infiltrate the business environment to the degree of which this product would have use beyond Munzer’s ‘enjoy’ task. 
Additionally, this paper doesn’t seem to may much attention to what is arguably the biggest drawback to touch-based modalities as we see them today: poor processing power and runtime. I would like to draw attention to the issue in that their performance testing only used a larger dataset that contained only 15MB of data, an amount of which many business and typical datasets would easily exceed. In fact, even with their example query (‘find all albums by Black Sabbath’), I’m pretty sure that unless they heavily restricted the original table (for example, to only contain doomer-sludge metal bands from Britain before 1980), even querying a database of all album-artist pairs would exceed the 15mb of their larger test size. Such a small dataset would also not address the dual issue faced by mobile developers in which they both need to design for rapid interaction (since touch-based feedback needs to typically happen quickly) and the generally memory-constrained environment that tablets and mobile devices operate in. Both issues were not adequately stressed-tested or accounted for in this paper, and stand as among the largest issues towards adoption as I see it. 

What are unique characteristics of touch modalities?
(consider them in general, beyond the specific paper)

With touch modalities as the authors describe, I think that the most unique characteristic (aside from the lack of precise definition and lingua franca defined by the traditional mouse and keyboard interface) is the mix of both expected speed and limited computing resources. This creates a unique situation in which applications need to be hyper efficient since they need to work with weaker processors than are normally found on PCs, while extracting higher and faster average performance (the idea of a computer ‘freezing’ now being relatively accepted in parlance, while a tablet ‘freezing’ is considered highly unusual). 

How could they be exemplified or improved upon beyond what you
have seen/experienced so far?

I think the first test/survey they could consider would be to engage in a query task which reflects a larger average file size than the 15mb that they tested on. As I noted before, touch-based modalities are subject to unique expectations in both constrained memory and speed, characteristics of which Nandi et al have not adequately addressed in their performance tests. Building a system/query algebra that is able to perform well for larger datasets under constrained memory conditions would go a long way towards proving the efficiency and usability of their proposed system. 

## Hazel Zhu: hz2653

What is this paper solving and to what extent is this a problem worth solving? (1-3 sentences)

The paper is solving the problem that while gesture has become a prevalent mode of interaction, users cannot use gesture to interact with databases. This problem is worth solving because gestural user interfaces have grown very popular, with various devices supporting such interfaces. Developing ways to interact with databases gesturally would allow users to interact with databases more conveniently and lower the bar of entry to data analysis. 

What makes the contributions unique as compared to prior work, and why is the problem difficult?

The contributions are unique because while different query interfaces have been developed and researched, they are limited to keyboard or mouse-driven interactions. The system introduced by this paper not focuses on a gestural interface that is able to effectively aid the users in articulating their intended queries. This problem is difficult because there is a wide range of possible actions on databases, and it can be difficult to analyze and guide the intended query of the user based on the gesture. 


What is the strongest point of this paper?  The weakest?

The strongest point of this paper is that the authors explain the models clearly. Although they have a number of technical terms such as query specifications, query intent and query context that can be potentially confusing, they give a clear definition for each term and the example walkthrough in section 2 also provides context for readers to enhance their understanding. The weakest point of this paper is that the authors can go into more detail in justifying their choices of the gesture vocabularies. Although the authors provide an example walkthrough for JOIN in section 3.3, it would be more solid if they can provide some justifications on the other vocabularies. 

What are unique characteristics of touch modalities? (consider them in general, beyond the specific paper)

- Touch modality requires immediate and direct feedback. If the systems takes a long time before returning any result, there will be a clear discontinuity between user’s gesture and the feedback which will affect the users’ experience.
- Touch modality is more casual. When a user issues a command using gestures, the user does not necessarily have a goal in mind, but may simply be exploring the interface.

How could they be exemplified or improved upon beyond what you have seen/experienced so far?

As one of the goals of using gesture as an interface is to facilitate more more casual and convenient interaction, I think it would be good to incorporate other modalities such as voice into the interface, so that users’ experience similar to their experience with other mobile devices can be simulated, making the interaction smoother. 

## zl2891: Charlotte Li

Q1. This paper proposes a gestural language and a system implementation of the language for directly interacting with databases in light of the increasing popularity of hardwares that allows user interaction mainly through touch. It is a problem worth solving since touch is a rising new modality in user interaction and prior systems mostly directly map isolated queries to gestures instead of taking into consideration query algebra, data and schemas. 

Q2. This system is unique compared to prior work in that, when constructing gestural queries and translating them into database queries, the language takes into account all contexts in the database (such as data, query algebra, and schema of the database). Hence this system is better at accounting for overall usability and effectiveness. This problem is difficult because the interaction is fluid in contrast to discrete keyboard interactions, and direct manipulation interfaces require constant feedback for each action. Additionally, having infinitely many possible ways of producing a gesture might overwhelm first time users of the system.

Q3. I think the strongest point of this paper is demonstrating the design decisions with JOIN as an example. This example answers my question about how the mappings from gestures to queries are chosen to construct the language. One possible weak point of the touch modality is that it is hard to apply it to very large and complex databases with many attributes, especially with operations such as JOINS. 

Q4. Some unique characteristics of touch modalities include 
1. Overall, touch is continuous both in time and space. Unlike discrete keyboard inputs, touch can vary on a continuous scale in both time (how long you press), space (where you press, how heavy etc). 
2. Due to the last characteristic, touch modality has an infinite search space in that there are too many possibilities in the way a user can produce a gesture on the screen
3. Touch modality provides very literal direct manipulation interaction while combined with particular feedback patterns from the interface. Specifically in that users are interacting with their fingers instead of through a tool that applies the interaction.

Q5. Similar to spreadsheet, touch might be restricted in terms of presenting/giving feedback on large datasets because of limited screen real estate. It is also restricted in the sense that it needs to provide intuitive touch patterns which might not be the same for everyone.

## awy2108: Alex Yao

This paper details the design of a database system that takes gestures as input. This problem is worth solving because tablets, smartphones, and augmented reality headsets are becoming increasingly popular for various applications. It is natural to explore the frontend design of a DBMS within these architectures.

The contributions are unique mainly because of the context based evaluation which allows for continuous interaction. Most other works involve single query APIs, where gestures can be used to conduct a single query. They do not necessarily involve information on the database schema or data. However, this work provides contextual querying along with a feedback mechanism, resulting in query refinement and better relevance. Further, this paper introduces probabilistic mechanisms to more accurately interpret user gestures.

Compared to papers of this type, I would say the evaluation section tests a good number of hypotheses. The evaluation focuses on the two major components to benchmark: user experience and system performance. The user experience experiments compare against console based SQL, a visual query builder, and the system the authors built. However, the actual users recruited for the study seem to be too narrow. It seems that the users did not have significant SQL experience and spent significantly more time using SQL than any gestural interface, which is not necessarily applicable to all potential users of such a system.

In my mind, the three most demanding parts about touch modality systems are 1) interactive response times, 2) gesture intuitiveness, and 3) completeness. First, most components need to run in interactive time to be useful in a gesture setting. Many users have low attention span when using mobile apps and expect actions to reflect near instantly. The paper acknowledges this as future work to increase interactivity for scaling to larger datasets. For gesture intuitiveness, users are generally accustomed to certain swipe and drag actions, and they may directly try to apply them to a new interface. It is difficult to inundate the user with many new interactions, so it is best to make use of consistent and intuitive actions. Lastly, most touch interfaces allow the user to interact with the entire visible screen. Since the visible area may be smaller, the interface must hide information within dropdowns and buttons. It is always a consideration to pack a complete set of tools into the interface.

 One potential improvement is combining the speech modality with this interface. Many applications offer a speech interface, where a user can input search commands or interact with different components of the interface. It could be easier to use speech to remove some of the overhead required with similar gestures. For example, filters which may be similar to sorts with the left swipe gesture could be disambiguated with a speech option which clarifies whether to filter or sort. 

## cee2130: Carlos Eguiluz Rosas

**Problem Solving:** Recognizing that most database querying systems require textual input to perform queries, the authors speculate the practicality and favorability of touch-based input for querying databases. This problem is worth solving since current research has begun investigating the use of other modalities for performing database querying (e.g. using one’s voice as input for querying a system). In addition, the touch-based modality is seen as a viable alternative given the rise of tablets (and other touch-based devices) and the general shift to no-code mechanisms of performing complex queries. 


**Unique Contribution and Difficulty of Problem:** The paper presents the following contributions
- Introduces the problem of gestural query specification. Given the rise of gesture-oriented interfaces, there needs to be a general concept or definition for a problem that will be present in all interfaces unless resolved.
- Proposes querying framework for specifying relational queries using a series of gestures. As the authors mention, this framework is not easy to construct since they have to consider how best to map gestures to querying operations, and the usability of such gestures given the limitations of gestures and complexity of queries. In this paper, the authors are list gestures for a set of common operations but acknowledge that there are more and better ways of using the gestures that users would be able to learn.
- Presents a gestural query specification system that provides feedback during the query process and is significantly more usable than existing querying methods. Given the previous two contributions, the culmination is a challenge, particularly the usability side.

**Strongest Point:** Not a point but an entire section where the authors overview the features of an ideal gestural query language that leverages a combination of algebraic, algorithmic, and design-based solutions. This breakdown asserts that the language must be flexible enough to perform the operations needed by the users while preserving its expressibility and method of deconstructing complex queries in a formulaic way.  

**Weakest Point:** (Minor) It wasn’t clear to me whether this would be an experiment conducted in 2D or 3D space given the definition of "gesture". Only when I read the experiment did I realize that this project used a tablet for capturing gestures. The lexicon use of "gestures", from my understanding, refers to hand movements in 3D space, therefore my impression was different. 

**Unique Characteristics:**
- 1 or more objects can be touched at (approximately) the same time using one or both hands in a continuous sequence
- Interacting spatially in an environment that can shift size (if needed); more intractable that voice
- Humans know how to physically map concepts based on prior experience (e.g. using the mouse to click/drag) so using touch as shown in this paper is practical
- Visual output is a given unless you’re experimenting with visually impaired users
- There are many ways to perform a gesture, so the method of interacting can be personalized to fit the user’s preferred method of gesturing

**Improvements and Exemplifications:** I know that this isn’t an HCI paper and that discussion qualitative reviews seem out of scope, but I would be curious to know how users felt about using touch and whether they felt comfortable querying with gestures as opposed to texting them. Apart from that, I would’ve liked to have read about limitations they’ve observed with gesturing and pairing gestures with visual output. There doesn’t seem to be a section addressing them. 

## jat2164: Jeff Tao

**Problem**

The authors note the proliferation of devices with touch and motion-based inputs (phones, tablets, body tracking systems), but that, at the time of writing, database interfaces are restricted to mouse and keyboard. Furthermore, gesture-based interfaces present unique challenges due to the need for direct manipulation interfaces with continuous feedback despite the large search space of possible actions that needs to be narrowed as the user executes a gesture.

**Contribution**

The authors model and solve gestural input as a classification problem. Doing so allows to solve the general problem of recognizing user intent from gestures without coupling the solution to a particular mapping of gestures to commands. 

**Strong & weak points**

In addition to their solution to the gesture classification system, the authors present GestureQuery, a gesture-based query system on relational databases. This helps to motivate how their gesture recognition system is useful and makes the design space of gestural query systems more concrete. I especially like the section on design considerations for joins, as it gives insight into how to approach interaction design for conceptually complex actions.

A weak point is the behavioral evaluation in terms of completion time. It doesn't seem to me that touch inputs ought to be strictly better than traditional interfaces, and this raises some doubts about using completion time as a metric with which to compare querying interfaces.

**Unique characteristics of touch**

One major difference between touch vs. mouse/keyboard is the significantly lower degree of pointing precision, due to the higher ratio of pointer size to screen size (finger to phone vs. mouse cursor to widescreen monitor). Furthermore, whereas a mouse features pointing and clicking as independently controllable inputs, touch inputs necessarily link pointing and clicking as touching.

**Improvements**

I don't actually feel that gestures are discoverable. In the case of phones, it is highly dependent upon the design conventions of the operating system: gestures that are common in iOS are not necessarily compatible with Android apps. Apple attempted to push 3D touch for years before giving up on it due to lack of discoverability. I'm curious about what else can be done for touch input to enable higher degrees of expression in touch-based interfaces.


## sc4294: Shelly Cheng

Q1: The paper presents a novel query specification system that allows the user to query databases using a series of gestures instead of traditional console-oriented SQL interfaces. The Next-generation computing devices ushered us into a new age of natural user interaction with data, and this research paper reimagines what it will look like for databases.

Q2: A lot of prior work is based on keyboards or mouse-driven interaction, and therefore, unsuitable for gestures, while this paper focuses on gestural querying. One of the largest challenges is that the space for possible actions in the database is large: 1) the action depends on the
underlying database query language, 2) the schema of the database, and 3) the data contained in it. Therefore, the DB systems need to "effectively aid the user in articulating the intended query using gestures.”

Q3: Strongest point: the research articulates clearly the motivations for building gestural query systems and present a workable solution.

What is the strongest point of this paper?  The weakest?

What are unique characteristics of touch modalities?
(consider them in general, beyond the specific paper)

How could they be exemplified or improved upon beyond what you
have seen/experienced so far?

## yt2448: YY Teng
 
**What is this paper solving and to what extent is this a problem worth solving? (1-3 sentences)**
 
The paper targets the problem space of data queries on touchscreen with gestures, motivated by the popularity of touchscreen interfaces which allow more direct manipulation with hands devoid of hardwares. First reason to explore the problem is to understand to what extent fitting traditionally discrete point and click query steps into the new interaction format of continuous gesture movements is possible, and understand its potentials and limitations. Second reason is to explore what types of data, types of data schema and types of query can be accomplished with gestural query. 
 
**What makes the contributions unique as compared to prior work, and why is the problem difficult?**
 
This paper proposes a query specification system that encapsulates a first attempt of comprehensive dive into gestural interaction with data in multiple data retrieval and manipulation levels. Prior works considers only the UI layer which has nothing to do with the underlying data. 
 
**Strong point**: Comprehensive high-level of the problem space is teased apart in multilevel data and data interactions. Section 2 Models and Preliminaries define the areas of considerations required to solve this problem, and invites researchers to think about them together. 
 
**Weak point**: While the paper claims that the gestural query interacts directly with data, it is not super convincing because the proposed system really acts as an intermediate layer translating gestures to query language, and depending on the query language to interact directly with the underlying data. I think the approach is reasonable, only that the writing needs to provide a little more justification on why positioning the system in this layer is the solution. 
 
**What are unique characteristics of touch modalities? (consider them in general, beyond the specific paper)**
 
-multiple touch points at the same time, enabling more functional possibilities than simply point and click

-continuous, as opposed to discrete inputs. When using pointers, each input is simply a click. When using touch, it’s hard to segment a really long complex stroke of fingers as individual inputs. 

-input speed is faster. Because without lifting fingers off the screen, users can continuously execute many inputs and simultaneously with many fingers; users are getting very skilled at that.

-less spatial precision in pointing. Fingers can be fat, screens can be small. Accidental touch is more likely than using a pointer. 

-text inputs are possible but undesired. Change of input modes is a challenge, stroke writing and interface manipulation are usually two different modes. 
   
**How could they be exemplified or improved upon beyond what you have seen/experienced so far?**
 
Gesture learnability can be improved. Some of the gestures seem to be a little too similar, for example, update and preview. Some of the gestures still require the display of an additional menu and a second step of selecting from that menu. Without the additional selection, the gesture interaction can be faster and more smooth. 
 
The queries shown in the paper are still relatively simple. I would ask the common question on scalability and performance for complex tasks. It seems scalability to big databases will not be affected, because the query specification system that translates gesture to query language is an isolated step to data retrieval and cache. I think this product has a lot of potential in applications, as people travel and conduct business meetings with ipads while needing data analytical support to make decisions. 
