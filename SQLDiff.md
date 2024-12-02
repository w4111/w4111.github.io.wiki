Group Members:
* ah4100 Robin Hwang
  * wrote the template 
* cr3157 Christian Romero
  * Wrote the problem, alternatives, and relationship with 4111


## Name of the Technology/Tool

When developing and maintaining databases, developers often need to compare two SQLite databases to understand how they differ - whether that's comparing a production database to a development version, checking how a database changed after running migrations, or troubleshooting data inconsistencies between replicas.
SQLDIFF is a command-line utility that comes with SQLite specifically designed to solve this database comparison problem. It examines two SQLite database files and identifies all the differences between them, including:
Changes in the schema (table structures, indexes, triggers, and views)
Differences in the actual data content within tables
Row-level changes (insertions, deletions, and modifications)
Here's a concrete example to illustrate its value: Imagine you're working on an e-commerce application and notice that the test environment's behavior doesn't match production. You suspect the database might be the culprit. Using SQLDIFF, you can compare the test and production database files:

### Database Comparison
When developing and maintaining databases, dev's need to compare databases to see/understand how they differ. It could be something from comparing a prod database to the dev version of that database, checking how a database changed after running a migration, or doing due diligence on data consistency. SQLDIFF is a command-line utility that comes with SQLite specifically designed to solve the issues of directly comparing SQLite databases. Similar to the comparison function EXCEPT in SQL, where EXCEPT compares the tables the rows between two tables, SQLDIFF will compare the difference in rows between two SQLite databases. Instead of having to manually check each table one-by-one which is time consuming, especially as databases get bigger, SQLDiff will allow you to find the exact rows that match and don't match between two databases. 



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

Construct and describe a compelling example for the technology that is motivated by one member's project 1 application.  The example and tutorial must be original.

#### Tutorial

Write a short tutorial on how to use the technology to solve the example.  It may help to link to a working example (github repo or colab notebook), or a Loom tutorial video.