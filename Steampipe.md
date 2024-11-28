* er2788 Emanuela Romanó
  * wrote the project

## Steampipe

### The Problem and Solution

* _What problem does Steampipe solve?_

  Steampipe streamlines the retrieval and analysis of data across cloud services and APIs. Traditionally, the process of obtaining information from various cloud platforms, SaaS applications, and other services would require access to multiple APIs, each with its own documentation and data formats. These processes find use in compliance checks, security assessments, and resource inventory management, all of which can therefore benefit from the use of Steampipe.



* _How does the technology solve the problem?_

  Steampipe provides a unified platform that enables you to fetch data from cloud services and APIs using SQL-based queries. It connects to data sources using a plugin model. These plugins make API calls to the data sources and the results are then stored into Postgres as ephemeral tables.

  Data sources that it can query include:  
  - Cloud providers like AWS, Azure, Oracle Cloud  
  - Structured files like CSV, YML, and Terraform  
  - Network services like DNS and HTTP  
  - Cloud-based services like GitHub, Salesforce, and ServiceNow

  
* _What are the alternatives, and what are the pros and cons of the technology compared with alternatives?_

  Alternative technologies include:
  * CloudQuery

* How it relates to concpts from 4111.  
* **NOTE: illustrating the relationship with concepts from this class IS BY FAR THE MOST IMPORTANT ASPECT of this extra credit assignment**

Remember, the more detailed and thorough you contrast the technology with the topics in class the better.
We've discussed the relational model, constraints, SQL features, transactions, query execution and optimization, and recovery.   Pick a subset of topics to really dive deep and compare and contrast the similarities and differences between our discussion in class and the technology.

### Tutorial

**Note: Installation is less relevant than a tutorial highlighting the main concepts as they relate to 4111.**

#### Example

Construct and describe a compelling example for the technology that is motivated by one member's project 1 application.  The example and tutorial must be original.

#### Tutorial

Write a short tutorial on how to use the technology to solve the example.  It may help to link to a working example (github repo or colab notebook), or a Loom tutorial video.