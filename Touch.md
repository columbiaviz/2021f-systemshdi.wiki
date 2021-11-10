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