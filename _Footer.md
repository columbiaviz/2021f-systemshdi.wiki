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
