Up to five students can be part of a team that contributes to a page.
List the UNI and names of your team members, and what each person contributed in sufficient detail that the staff can identify your contributions.

* jmy2134 Jessica Ye
  * Overview
  * Problem & Solution
  * Alternatives (Pros & Cons)
  * Relation to W4111
* jj3390 Joseph Jojoe

## In-DB Machine Learning (Apache MADlib)
[Apache MADlib](http://madlib.apache.org/) is an open-source library for scalable in-database analytics. It provides parallel implementations of mathematical, statistical, graph, and machine learning methods and functions, supporting both structured and unstructured data. MADlib runs on Greenplum database (GPDB) and PostgreSQL.

![High-level Overview of MADlib's Architecture](https://cwiki.apache.org/confluence/download/attachments/61328388/madlib%20architecture.png?version=1&modificationDate=1447463231000&api=v2)
_Figure 1. MADlib Architecture has three primary components: 1. the Python driver functions, 2. C++ implementation functions, 3. C++ database abstraction layer_

#### Features

The following are features of MADlib that can be implemented using the library.
1. Classification
2. Regression
3. Deep Learning
4. Clustering
5. Topic Modeling
6. Association Rule Mining
7. Descriptive Statistics
8. Validation

### The Problem and Solution
* Explain the problem that it solves.
* How does the technology solve the problem?

#### Problem
Currently, data scientists (and other s

#### Solution

### Alternatives (Pros & Cons)
MADlib stands out from other alternatives—typically offered by cloud data storage providers—by allowing deployment on user-configured, locally scalable distributed systems (on-premises servers). This allows greater flexibility with server and model hosting and querying.

#### General Pros:
* **Performance** - When using MADlib on Greenplum Database (GPDB), MADlib is fully parallelized, which enables significantly higher performance on larger datasets, when compared to the runtime and performance with R or Python libraries. 
* **Scalability** - Since MADlib operates on a distributed system, like GPDB, you can increase the system's capacity to handle larger datasets and more complex computations, by adding more nodes. Adding nodes increases the system's capacity to handle larger datasets and more complex computations. In contrast, R and Python libraries are limited by the amount of data you can load onto a single node. Model accuracy improves with more data. 

#### General Cons:
* **Installation and Version** - Using MADlib requires the configuration of either a PostgreSQL or Greenplum database server. Furthermore, in order to use MADlib with PostgreSQL, you must be on Python Version 2.7 - currently, Python 3.x is not supported. This made it difficult for us to test and create different models using MADlib with Google Colab. 

#### Alternatives 
* **Google BigQuery ML** - Google's service lets users create and run machine learning models by using GoogleSQL queries. BigQuery ML allows access and use of Vertex AI models and Cloud AI APIs to perform AI tasks like text generation or machine translation. Users can also use internally trained models, built into BigQuery ML, or import custom models trained outside of BigQuery (and perform prediction within BigQuery afterward). 
  * Pros: Similar to MADlib, users can use existing SQL skills to build and evaluate models, and generate results from LLMs and Cloud AI APIs. "Brings ML to the data" - reduced complexity, since fewer tools are required (can do everything on Google BigQuery)
  * Cons: Not run locally, more expensive to train and run queries with the models. Serverless architecture - Google manages all the warehouse's aspects. Resources are allocated automatically, rather than managed by the user.
* **Amazon Redshift ML** - Similar to Google's BigQuery ML, users can create, train, and deploy machine learning models using SQL, using Amazon's Redshift data warehouses. There's no need to learn new tools or languages, as the service allows the user to create and train Amazon SageMaker machine-learning models using user data (and query on the trained model). Users can also bring their own model for local or remote inference.
  * Pros and cons are similar to Google's BigQuery ML.
  * However, one key positive of choosing Amazon Redshift ML over BigQuery is Redshift's more traditional architecture based on a cluster of nodes, that allows for parallel processing architecture to distribute queries, leading to faster speeds. 


### Relation to W4111

* How it relates to concpts from 4111.  
* **NOTE: illustrating the relationship with concepts from this class IS BY FAR THE MOST IMPORTANT ASPECT of this extra credit assignment**

Remember, the more detailed and thorough you contrast the technology with the topics in class the better.
We've discussed the relational model, constraints, SQL features, transactions, query execution and optimization, and recovery.   Pick a subset of topics to really dive deep and compare and contrast the similarities and differences between our discussion in class and the technology.

MADlib allows 

### Tutorial

**Note: Installation is less relevant than a tutorial highlighting the main concepts as they relate to 4111.**

#### Example

Construct and describe a compelling example for the technology that is motivated by one member's project 1 application. The example and tutorial must be original.

#### Tutorial

Write a short tutorial on how to use the technology to solve the example.  It may help to link to a working example (github repo or colab notebook), or a Loom tutorial video.

### Sources
* [MADlib Wiki](https://cwiki.apache.org/confluence/display/MADLIB/Apache+MADlib)
* [MADlib Documentation](https://madlib.apache.org/docs/latest/index.html)