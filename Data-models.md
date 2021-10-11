### Instructions

Over the next several weeks, you will practice writing paper reviews similar to
reviews written for research paper submissions.  [The readings list page](https://columbiaviz.github.io/2021f_w6998/papers) 
links to some "how to review" papers.   If in doubt, compare with alternatives/related work.

This review will be for the required **Instrumental Interaction** paper.

Use the following template and add your review at the bottom of the page.

```
## YOUR UNI: YOUR NAME


What is a data model?  

What is an example of data today that would benefit from a different 
data model than those discussed in the paper?  


How is it (or how should it be) queried?


What makes non-relational models (such as JSON or graphs) challenging to support?
What are its benefits?

How does the underlying data model affect the data interface design (such as
its expressiveness, interaction design, task-appropriateness) and/or the 
interface's underlying language?  Construct an example to illustrate your point.

```


# Reviews

## zl2891: Charlotte Li

Q1. A data model is a system that determines how data are categorized based on their attributes and how data items relate to each other. 

Q2. An example of data that is popular in the current day is natural language data, which cannot exactly be captured by either a relational or a non-relational data model described in the paper since there are layers of relations between phonetics, morphology, and semantics of any natural language, and the utterance of natural language is not always regular. I imagine querying natural language in the current era focuses on a particular level of natural language (usually lexical), it would be interesting to see how either semantics or phonetics can be queried. 

Q3. Non-relational models such as JSON and graphs are hard to support for a few reasons. For one, because Key-Value Stores such as JSON allows semantic heterogeneity in data records, it is hard to write processing queries for it. Another reason is that the complexity of non-relational models makes constructing views for the data model hard. The benefits of the non-relational model is that it allows more freedom in free text data that users can input by themselves, and it also doesn’t have restrictions such as existence dependencies. 

Q4. The underlying data model will affect the data interface design in several ways.
1. Retrieval: data retrieval differs based on the data model, and having different retrieval methods not only impacts the performance but also determines how data can be manipulated (such as aggregation, grouping etc.), which corresponds to the expressiveness of the interface language.  
2. Relational vs. Non-relational: while relational data directly points to tabular layout of data interfaces it might be restricted in presenting data in a node-link diagram. Thus, the underlying data model also restricts the possible interactions of an interface and in turn also restricts the type of tasks that can be performed with the interface. 

A particular example that illustrates these points is VisQL and the underlying relational data model that it supports. VisQL is largely designed for tabular layout of data graphics and it is hard to imagine using it for node-link data. It also has some restriction on how aggregation can be performed as well as restriction on hierarchical data. 

## sc4917: Samuel Coburn

A data model is a model which describes a given set of data and the relational qualities amongst the data itself. Data models can describe data in multiple ways. For example, the relationships between models can be described in a hierarchical manner or in a relational manner.

An example of a data set that does not fit into the types of data models explained in the paper would be corpus data used to create word embeddings. This kind of data set is typically represented using one-hot vectors and sparse matrices, which would not fit into any of the model types described in the paper. With this kind of data, the one-hot vector is the closest thing to representing a “query”, as the vector would describe the representation of a single word from the data set. 

The challenging aspect of non-relational databases is the ability to translate the data held within the database into an understandable and digestible format (like a table). A benefit of using non-relational databases is that non-relational databases provide adaptability to the developers, allowing them to tune the database functionality to their specific application in a manner less restrictive when compared to relational databases (for instance, the use of graphs).

The type of data model used to store the data is crucial in determining the functionality and presentation of the data interface design. When using a model like a relational database, the data interface can easily provide detailed information to the user. The user can easily generate queries using a language like SQL, and the data interface can present the information in a tabular format. If using a non-relational data model, it is more difficult to have the same level of expressiveness (as described above). A widely known example would be the website for IMDB, the internet movie database. The underlying model type of IMDB is a relational data model. As such, the website supports simple searches on the database and it is capable of retrieving the necessary information and presenting it to the user in a digestible manner.  

## kg2949: Kevin Gao


What is a data model?  

A data model is is a model/formal method to describe the encoding and organization of data for a data management system. 

What is an example of data today that would benefit from a different 
data model than those discussed in the paper?  
How is it (or how should it be) queried?

One dataset that might be better served by a different data model than noted would be in modeling a social network (or work network featuring mutable users), in which one may want to find relations between users based on mutable sets of attributes (such as changing likes, groups, networks, etc). Common discussed models (such as relational models and standard network models) can be used to find users based on characteristics, but are not adequate for finding structural clusters or similarity in a network. For example, if one wants to make a query for ‘close friends of X’, under current models one would need to have an idea of X’s likes, common interests and communities and guess at his friends. However, if there were to be a database model based on structural stenography, one might be able to find friends of X from stenographic traits, such as deeply connected mutual friends or based on the diameter of its cuts/sector in a social network (and one would query this model by possibly offering either a network feature, such as cut, clique size or tightness measures, as well as possible individual node ids). 

What makes non-relational models (such as JSON or graphs) challenging to support?
What are its benefits?

One reason why it might be difficult to support non-relational models is due to the ill-definition of what a data entity might require or what its relations are. We note that at the end of the day, data systems need to be able to support both logical and data independence. One issue with certain non-relational models is that at times the corpus of data to be acted on is ill-defined (especially as noted with networks). With a relationship model, the system can treat the data as set at a time and load in the sets it needs to work with, whereas in certain network models (as noted with CODASYL), oftentimes the system would need to load in all data in the network. That might lead to data dependence issues, as well as runtime concerns. Furthermore, non-relational models might not always be set-at-at time defined, which makes compartmentalizing data more awkward, leading to variants of record-at-a-time systems, which are less portable and require more hand optimization. 

How does the underlying data model affect the data interface design (such as
its expressiveness, interaction design, task-appropriateness) and/or the 
interface's underlying language?  Construct an example to illustrate your point.

The underlying data model (and storage/physical data assumptions) can dictate the data interface design based on what is actually possible or feasible given  the underlying implementation. For example, in the example noted in the reading for IMS), if the underlying data were to be stored in a hash, then one might not be able to find larger/smaller values for a value easily. Similarly, if data were to be stored sequentially, then adding/deleting data would become a problem, and thus the database might not support add/remove tasks and would only support read operations. As such, an IMS model that stored its data in contiguous memory might be adequate for a dictionary that is meant to be immutable in the future (for example, as a historical archive of a Dungeons and Dragons 1st edition booklet which will never change in the future), but for a dynamic use (such as an e-copy of the DSM-5 to be used in everyday use, and as such might need to be updated as more science becomes available), said IMS implementation would be wholly wanting. 

## hp2565: Haoran Pu
 
 - Q1: Data model is a system where the input is data (value grouped by attributes) and output is a record in a database where the record will be rendered if the user imposes a related inquiry.

 - Q2: All of the DM (relational or non-relation) mentioned in the paper are still object-oriented (we treat data as object and relation/non-relational DM only depends on whether there is a relationship model). This means, state-based data such as rigorous mathematical proof is out of the consideration in any of the DM. In such case, the retrieval system will be followed some proof system (such as PK-phi where phi refers to the Axioms of the field), and a record will be a schema-free record where it has a pointer to either end of proof or another state where the current state is a logical consequence of the parent state. Then for the query (e.g. what's the proof of "for all real numbers r, there is a natural number that is greater than it"), we have a formal second-order logic description and the DM applies state backtracking to find the proof.

 - Q3: 
   - Difficulties: if it has a rigid data schema, then we are storing redundant data (each company is a JSON object where it has attributes of a list of suppliers) in physical storage, which is challenging for maintenance like one of the suppliers is renamed: in such case, we need to alter all records or we introduce inconsistencies. And if it does not have a rigid data schema (schema-last), attribute inference is hard to automate (some records have the attribute "work_for" while others have "employed by"), which imposes challenges on user inquiry for knowing the accuracy statistic measures.
   - Benefits: Certain applications are challenging for a rigid schema (required by relational DB) such as resume, in such case, non-relational DM can perform schema-last application to store the data efficiently.

 - Q4: DM to interface language:

  - Expressiveness: one factor can be schema-first/schema-last: in the first case the interface language can take the input data's structure as fixed after imposing a query while in the second option, interface needs some inference rules to decide the attributes which are semantically equivalent but not syntactically equivalent.

  -  Efficiency/Appropriateness: the interface language I/O data schema has a connection with DM's schema: if both have the same schema then the rendering/retrieval process will be efficient and vice versa.

  - Design Dependence: interface languages' scope of data is a subset of DM's scope: a rigid DM enforces a rigid interface language scope of data.




## by2297: Ben Yang

A data model is a system of organizing data formats and how specific data and portions of that data relate to one another.

Speech data would definitely benefit from a data model different from the given types in the paper. Hierarchal doesn't make too much sense unless we are talking about inter-sentence tokens that depend on each other, but that would also ignore intra-sentence relationships unless another hierarchal model was layered on top, which seems unwieldy. The network data model wouldn't work as well since we need a way to talk about inter and intra sentence relationships between the speech data. Entity-relationship makes some sense, but again, we would also ignore that multiple tokens have different meanings when taken in different contexts, so the speech data would be hard to parse into a singular relationship based on the tokens. Object-relational would work slightly better since we can consider each utterance as a datapoint and can merge similar-sounding utterances into each other based on how similar they are.

Given my limited knowledge in natural language databases, I would imagine that such data needs to take into account both the underlying meaning and how each individual token in the utterance sounds. You could perhaps do something like SQL, but also be able to view the speech data in different dimensions based on whether you care about suffixes or prefixes, how the utterance sounds before the data is processed into text, and what specific language the data is in. 

Non-relational models such as JSON or graphs are challenging to support because usually, non-relational models don't have constraints on the relationships between data, which means that the user has to make additional checks to make sure data integrity is high. It is also hard to index data in a non-relational model as well, requiring some sort of harder processing algorithm to get queries fast. However, non-relational models are flexible and can usually handle modern unstructured Big Data inputs. They also don't require the user to build up a schema as in a relational database, and therefore a user can get started more quickly with non-relational models.

The data model should have a large effect on the interface design and language. For example, if your model is object relational, your queries to the database should focus less on loading up the entire database in any given setting and focus on making sure the selected common columns are front and present in any given queries. In SQL, the WHERE tag is verbose and flexible, allowing users to take full advantage of the object-relational data model and also makes it easy for users to load and explore data quicker in a relational manner. On the other hand, a language for a graph-based data model would look very different. In this case, you would want your language to robustly capture the types of connections between the objects, and not just blindly select a column to get a result. How far a data object is from another object should be taken into account, and the distance should matter based on a set metric. For example, in a friend graph, you might want to query for third-level friend connections - which might be easy to calculate in a graph based database, but very hard to select for in a SQL-type language, unless that specific relationship was laid out clearly.


## sl4922: Su Li

1. Data model is a model to describe a group of data, their attributes and the relationship between them.

2. Stonebraker & Hellerstein classified schemes into four types: ones with rigidly structured data, ones with rigidly structured data with some text fields, ones with semi-structured data and ones with text. XML is in the third type. JSON is another data model that wasn't not discussed in the paper. It is similar to XML where it also is an example of semantic heterogeneity. Therefore, to query a group of json would look like:
```
Find Supplier(SNO=16)
Until no-more{
	Find "Part" key
	Find "Color" key within part object
	check if "color:red"
}
```


3. The reference(foreign key) is weak in non-relational models. Take JSON as example, you can reference a value of a key but since there is no constrain to ensure the existence of the key, the data can easier to inconsistent/corrupted.

  In JSON, it is also hard to represent relation. In the example of supplier and part, there will be a "part" key under supplier object, but their relation can not be represented there.

  However, they are also more flexible since there is no strict schema enforced on the data. JSON is semi-structured and graphs can build relationship record-a-time. 

4. Data model can affect data interface design as well as its language. Take IMS as example, its hierarchical data model and the way it generate HSK made it easy to store nested data without presenting the relation ship in a messy way. (Eg.store->supplier->part->component->material). It is inappropriate for storing data where an entity have more than one parent entity. Due to the structure of IMS, updating field/data is a hard task(lack of logical data independence). Its underlaying language cannot optimize by itself - when querying for a non-root key, if it's hierarchy(parents) are not provided, the query will have to go though each record and check the non-root key. Instead, the user will have to specify the parents' key to optimize the query. 

## jat2164: Jeff Tao

**What is a data model?**

A data model defines units of data (records, rows, values), the relationships between those units, and how the data are organized, both logically and physically. The data model also informs how data are queried (record-at-a-time vs. set-at-a-time, parent → child navigation, joining, aggregation).

**What is an example of data today that would benefit from a different data model than those discussed in the paper? How is it (or how should it be) queried?**

Though it was referenced in the Object-Relational section of What Goes Strong Comes Around, UDTs and UDFs don't seem like a satisfying solution to the problem of spatial data, and we would want a data model and querying engine capable of expressing complex geometric relationships. When querying spatial data, physical (spatial) relationships are the most important type of query (e.g. "all municipalities whose borders are completely within 30 miles of New York"). We probably want such a model to support arbitrary polygons and enable different types of spatial transformations (e.g. convex hull) to trade off between accuracy and speed. Furthermore, spatial data might even be non-rectangular (map projections distort the spherical coordinate system of the Earth's surface).

**What makes non-relational models (such as JSON or graphs) challenging to support?
What are its benefits?**

Document-style databases (such as JSON databases) make it easy to express records (objects with multiple fields, including sub-objects) that have complex data types, which is a good match for the object/record data types of many high-level programming languages. Since object schema may change as application code changes, these databases typically do not have rigid (schema-first) type declarations. This can make it challenging to write performant queries, since there may not be an index suitable for a given query. Additionally, the flexible schema means that application code must be backwards-compatible and be able to handle missing/incompatible fields.

Graph databases make it easy to express relationships between data types. Since relationships are reified as part of the database schema, traversing paths of multiple edges is the natural way to query a graph database (e.g. person → friends with me → lives in NYC) in a way that would require multiple layers of joins in a relational database. As in network databases, there may be multiple ways to retrieve the same node. One major challenge with supporting graph databases is that persistent memory is inherently linear, so physical representation of the graph requires a level of indirection through a different storage design (such as a key/value store, or by storing node - edge - node triples in a relational table). 

**How does the underlying data model affect the data interface design and/or the interface's underlying language?**

The underlying data model strongly influences what is easy to express in the data interface/language. In the original hierarchical (IMS) model, it would have been challenging and expensive to express relationships between elements deep in the tree. It's technically possible to express any sort of link structure by performing enough full database scans, but obviously the representation chosen by the data model makes some shapes more easily expressible than others.


## cc4651: Chuhui Chen
Q1: Data Model describes how data is structured and stored in the database.

Q2&3: Video would benefit from a different data model than those discussed in the paper. The key attributes are hidden in the content which is continuous changing as the video goes on. How can we store and retrieve key information for each part of the video? I imagine it can be queried by cut video into various pieces and store related key attributes individually. When a user query such an object, we can either give the user a piece or the whole video like a montage.
 
Q4: We trade flexibility with formality. Without clear guidelines on structure,  non relational data models are challenging to support.  As a trade-off, its capability is less limited since they don’t need to adapt various constraints.

Q5: Based on the database structure,the data interface’s task-appropriateness is greatly different. In Microsoft SQL Server, users can create tables using its interface to update the schema. This functionality will be inappropriate for any nosql DBMS since there is no such thing as schema. 


## hz2653: Hazel Zhu

1. A data model is a model that determines how data are organized by their attributes and standardizes how they relate to each other. 

2. Modeling relationships such as the closest connection between two people in a social network would benefit from a different data model, specifically a graph model. The way to query such a relationship would be using graph algorithm to find the shortest path between two nodes which represent the two people in the social network. 

3. It is challenging to support non-relational models because unlike relational models which organize data in rows and columns and have foreign keys to link between various tables, non-relational models organize data by key-value pairs, and it is difficult to enforce the relationship between data items. While relational models have constraints imposed on its keys to ensure the integrity of data, the same constraints can be difficult to enforce on non-relational model due to the absence of a clear structure. However, it is because of this lack of rigidity that non-relational models possess higher flexibility that allows faster speed and lower cost.

4. The underlying data model would greatly affect the data interface design. Firstly, its expressiveness will differ based on underlying models: while it is relatively easy to manipulate data by aggregation or grouping on a relational DBMS, it is impossible to do so in IMS. The interaction design would also change: while the OR model allows user to have their own user-defined data types, operators, functions and access methods, such functionalities are unsupported before this era, making queries that involve further data processing inefficient to perform. 

## cab2299: Ciaran Beckford

The data model is a model that describes how data should be organized. The manner in which it is encoded is up to the model. One of the more popular models is the relational data model which became very popular in the 1980s. There are also non-relational data models like graph models. Neo4j is a popular graph database that encodes data in nodes and their relationships to one another. 

Data pipelines with high volumes of data that need to be consumed in real time without any loss would benefit from a different data model. I believe there are distributed systems like Kafka that are suitable for this purpose.  

CODASYL was a non-relational graph/network database that offered no logical data independence or physical data independence. Logical data independence means that any changes to the conceptual model would not affect the applications interacting with the system. Physical data independence means that any changes to the physical layer of the system won’t affect the higher level abstractions. The CODASYL proposal lacked both independences, was extremely complex, and had rather slow load times. The benefits that it did bring was that it was more flexible than the previous IMS hierarchical system. 

The data model is the conceptual link between the physical layer of the database and the external interface. The model affects how queries will be performed on the data, the performance of the system, and the overall design of the system. For example, the relationship model allows the user to define views, tables, indexes, and other logical data structures whereas the physical layer is kept separate. One of the popular features that arose in databases was the concept of the stored procedure. This allowed the application / user to pass parameters and call a function stored in the database instead of continually interacting with the database. The data model allowed for the flexibility for this feature to arise and thrive. 


## sc4294: Shelly Cheng

Q1: Data model is an abstract model that organizes data elements and standardizes how they relate to one another and to the properties of real-world entities. 

Q2: Store time-related data: we need a time-series db stores sequences of values that change with time.

Q3: Yes. Time-series data are essential in cloud monitoring and debugging. Computer software companies such as Splunk and Datadog build their core business models around it. Those companies have a series of technology that they used to indexing the logs and help other businesses to troubleshoot their cloud infrastructure. 

Q4: JSON uses a key/value store, which is essentially a large hash table, while graph data contains two types of information, nodes and edges.
Nodes represent entities, and edges specify the relationships between these entities.


key/value store is essentially a large hash table. You associate each data value with a unique key, and the key/value store uses this key to store the data by using an appropriate hashing function. The hashing function is selected to provide an even distribution of hashed keys across the data storage.
​
Most key/value stores only support simple query, insert, and delete operations. To modify a value (either partially or completely), an application must overwrite the existing data for the entire value. In most implementations, reading or writing a single value is an atomic operation. If the value is large, writing may take some time. Therefore, key/value stores impose limits on the maximum size of values and the stored values are opaque to the storage system software.

The purpose of a graph data store is to allow an application to efficiently perform queries that traverse the network of nodes and edges, and to analyze the relationships between entities. Many graph databases provide a query language that you can use to traverse a network of relationships efficiently. 

Q5: To perform effective analysis on time-series data, Splunk essentially created its own version of SQL called [SPL(Search Processing Language)](https://www.splunk.com/en_us/resources/search-processing-language.html). The language essentially transforms massive amounts of machine-generated data into time-series events that can be used to answer business and operational questionsin real-time. It combines the best capabilities of SQL with the Unix pipeline syntax, so users can 
* Access all data in its original format
* Optimize for time-series events
* Use the same language for visualizations

Reference：
1. Non-relational data and NoSQL: https://docs.microsoft.com/en-us/azure/architecture/data-guide/big-data/non-relational-data

## awy2108: Alex Yao

A data model is a conceptual way of organizing data stored on a computer. A specific data model definition proposes the logical representation of data and their relationships. Aspects such as the physical storage, querying methods, and update methods are defined on top of data models.

An example of data that could benefit from a different data model than those discussed is time stamped data. This data might be stock prices logged in an exchange, or sensor data sent over a period of time. Most queries over time data are aggregation queries with some degree of granularity. For example, one might want to look for spikes in sensor data by scanning for regions of higher than average output. It’s also easy to imagine cases where the desired tuple schema changes with time. You still want to query over your historical data, but maybe in the future you add new sensors which can record extra information. 

For this use case, a data model based on timestamp specific sequential data could be optimized. We note that there probably are not many joins on time stamped data, since logically that eliminates the time annotation of two events. We are probably also more concerned with statistics like cardinality, since high cardinality events could be more costly to store. We also have a very natural index on the timestamp values which could be optimized for aggregates and range queries.

Non-relational models such as JSON are specifically difficult to support because of the technical performance and efficiency challenges with querying and storing such data. As presented in the paper, similar formats are very useful for in memory communication. JSON files are commonly used in web protocols to communicate data between machines. However, databases relying on the format would lose a lot of existing compression techniques in storage resulting from repeating types. However, JSON is still widely used because it stores schema information within messages. It’s easy to query in memory and highly adaptable. It can support schema updates which may be common in modern day iterative software development.

The underlying data model influences the types of data interfaces which would be easily executed. While most data models could support arbitrary queries with extensive extra computation time, interfaces usually require real time responses. As such, interfaces may need to consider the underlying data model to determine what operations could be supported in real time. For example, a pure ER model that does not support UDF types would be much slower at creating a geographical visualization of population that has zoom in+out features.

## yt2448: YY Teng
**What is a data model?** 

Data model is a structure that constructs physical and logical data in databases. Data model enables and restricts how data is stored, and how languages interact with the data.
In some cases, a new data model is created to facilitate an existing language to manipulate / interact with the data. In other cases, it is created to improve efficiency in database storage and manipulation, such as physical and logical independence, and loading time. 
 
**What is an example of data today that would benefit from a different data model than those discussed in the paper?  How is it (or how should it be) queried?**

Metaverse, a virtual 3D environment where data is stored and manipulated as virtual objects. The data, for example internet URLs, are relational; while the virtual objects are non-relational. There presents a challenge for a date model to support both entity-relational and object-relational manipulation. Perhaps the data model needs to support translation between entities (and their attributes) and objects (or a cluster of objects), in correlation to their geographic points in the virtual environment. The query is a two dimensional, even three dimensional search; and on top of that, it needs to search by virtual geographic locations as well as underlying data entity relations (which could be geographically unrelated). This might be a “schema last” system, superimposed with a geographic network system. But I’m not sure what it takes to bridge the two and make an integrated model. 
 
**What makes non-relational models (such as JSON or graphs) challenging to support? What are its benefits?**

The unknown of what types of physical and logical data could be added to the system in the future makes it challenging to support. The benefits are flexibility and scalability. Many types of infrastructure nowadays must support such unpredictable expansion, such as the internet, blockchain (?) and lifelog. 
 
**How does the underlying data model affect the data interface design (such as its expressiveness, interaction design, task-appropriateness) and/or the interface's underlying language?  Construct an example to illustrate your point.**

Data interface is designed to query datasets of a certain type of data model. For example, Tableau is useful in querying relational data models, because it supports drag and drop physical data and reveals logical data on a table-based visualization. However, it cannot be used to express geographic data models because it does not support network two-dimensional search. 

