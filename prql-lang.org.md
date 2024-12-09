* al4576 Alice Lin
  * wrote the template 

## Name of the Technology/Tool

PRQL (Pipelined Relational Query Language)

### The Problem and Solution

SQL, despite its widespread adoption since the 1970s, faces significant limitations that limit its effectiveness in modern database environments. When dealing with intricate queries and huge datasets, the language's scalability issues frequently result in resource-intensive procedures and performance loss. When working with numerous tables or sizable datasets, the intricacy of join procedures can significantly affect query speed. Developers can find it difficult to fully utilize SQL's capabilities due to its steep learning curve for advanced features and optimization strategies. As applications grow in size, performance problems become more noticeable because poorly constructed queries can result in hidden bottlenecks, decreased throughput, and higher resource usage. To preserve system efficiency, these constraints frequently call for meticulous query tuning and frequent performance monitoring.

To fix these problems, PRQL (Pipelined Relational Query Language) introduces a pipeline-based approach where transformations flow logically from top to bottom, making queries easier to read and maintain. The language incorporates modern programming features such as variables, functions, and improved null handling, while eliminating common SQL pain points like trailing comma issues and repeated column references. PRQL's design philosophy is to be pipelined (obviously), simple, open, extensible, and analytical. That is to say, each line of the query is based off the previous line’s result, queries are simple to compose, the language is open-source, is meant to be bulit upon, and prioritizes analytic queries.

PRQL's architecture is based on a curated set of orthogonal transformations that combine to form a coherent pipeline, making queries both composable and extensible. The language compiles to standard SQL, ensuring compatibility with existing database systems while providing additional benefits like column lineage tracking and type inspection capabilities. In addition, if PRQL doesn't offer an implementation for SQL features, SQL can be embedded directly in the code.

There are alternative query languages to PRQL, however each come with specific limitations. For instance, dplyr and dbplyr offer pipeline-based data processing, but they are only compatible with R and need a R runtime in order to compile SQL. Kusto Query Language (KQL) also has a pipelined syntax, but only works with Kusto-compatible data. N1QL offers a SQL-like syntax and mild learning curve but is only intended for JSON data in Couchbase services.

PRQL distinguishes itself through several unique advantages. Because it's a new language, it allows compilation to multiple SQL dialects while maintaining compatibility with any SQL database. The developer experience is significantly enhanced through its clear pipeline structure, simple to use and read syntax, and straightforward query modification capabilities. This combination of factors sets PRQL apart from alternatives that typically restrict users to specific ecosystems or databases.

However, the biggest con of PRQL by far is that PRQL doesn't support INSERT, UPDATE, or DELETE operations. By design, PRQL restricts development to only SELECT operations in order to excel at data analysis and transformations. Thus, even simple operations like creating and populating temporary tables require traditional SQL. This poses data pipeline issues, where analysts must translate their PRQL code to SQL before they can be used in a production data pipeline.

* Explain the problem that it solves.
* How does the technology solve the problem?
* What are the alternatives, and what are the pros and cons of the technology compared with alternatives?  (what makes it unique?)
* How it relates to concpts from 4111.  
* **NOTE: illustrating the relationship with concepts from this class IS BY FAR THE MOST IMPORTANT ASPECT of this extra credit assignment**

Remember, the more detailed and thorough you contrast the technology with the topics in class the better.
We've discussed the relational model, constraints, SQL features, transactions, query execution and optimization, and recovery.   Pick a subset of topics to really dive deep and compare and contrast the similarities and differences between our discussion in class and the technology.

### Tutorial

**Note: Installation is less relevant than a tutorial highlighting the main concepts as they relate to 4111.**

#### Example

Construct and describe a compelling example for the technology that is motivated by one member's project 1 application. The example and tutorial must be original.

#### Tutorial

Write a short tutorial on how to use the technology to solve the example.  It may help to link to a working example (github repo or colab notebook), or a Loom tutorial video.