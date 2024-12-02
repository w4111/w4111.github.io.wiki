Group Members:
* ah4100 Robin Hwang
  * wrote the template 
* cr3157 Christian Romero
  * Wrote the problem, alternatives, and relationship with 4111


## Name of the Technology/Tool

### Database Comparison
When developing and maintaining databases, dev's need to compare databases to see/understand how they differ. It could be something from comparing a prod database to the dev version of that database, checking how a database changed after running a migration, or doing due diligence on data consistency. SQLDIFF is a command-line utility that comes with SQLite specifically designed to solve the issues of directly comparing SQLite databases. Similar to the comparison function EXCEPT in SQL, where EXCEPT compares the tables the rows between two tables, SQLDIFF will compare the difference in rows between two SQLite databases. Instead of having to manually check each table one-by-one which is time consuming, especially as databases get bigger, SQLDiff will allow you to find the exact rows that match and don't match between two databases. The following example illustrates a very common use case:

Developers often test new features in a developer database before changes are committed to the production database. Say a dev creates a feature that requires a phone number and so they add a 'phone_number' column to the USERS table. The features tests well and is committed to production. However the prod database wasn't updated to have a 'phone_number' column for the USERS table. Thus when the feature is accessed the application crashes since the feature is trying to pull from a column that doesn't exist. With a simple check using SQLDiff, it would've been immediate that there is no equivalent rows between the prod/dev database in the USERS table since the dev database has an extra column. This is a great example of how comparing two databases can be a useful check for developers.

### Alternatives and Pros/Cons of SQLDIFF
Although SQLDIFF does solve a unique problem to Database comparison, it's scope is quite limited as it is completely restricted to SQLite. Thus, we will analyze competitors in SQLite and for general databases. 

**SQLite DIFF ** is essentially a paid version of SQLDIFF that is way more robust. Some key differences are 1) schema is also compared in addition to the data. So it's not just rows that are being compared but rather tables AND columns, Triggers, Views and Indexes. SQLite Diff gives a much more in-depth true comparison between two database files. 2) There is also a graphical component, changed/updated schema and data are displayed with yellow highlighting to show the difference between two files in a user interface. 

** RedGate SQL Data Compare **  is a powerful enterprise tool that works for SQL Server. Data Compare does a multi-layered analysis that looks at table structures, column definitions, relationships between tables, stored procedures and security settings. Each element is examined to find the differences between two databases in a visual interface that shows exactly where the differences are. It goes beyond just comparing row by row per table and actually looks at the fundamental structure of the database. Of course, this is an enterprise tool so it's going to be significantly more robust than a small add-on like SQLite DIFF or an included functionality like SQL DIFF.

The two examples highlight the type of alternatives to SQLite's SQLDIFF, on one hand you have small applications like SQLite DIFF that are a bit more robust and make it easier to spot differences in data. On the other hand, you have a fully-blown enterprise level tool that not only shows you the difference between table data but also goes ahead one step further and shows the full difference between internal table structure. Most popular databases either have some form of built-in functionality like SQLDiff or have paid enterprise applications that do what SQLDiff does and more. Overall, database comparison tools all can point to differences in data, and the use case as always will determine the exact tool we choose. If we are just purely looking for differences in records than SQLDIFF is the most straightforward and easiest to work with, but if more functionality such as a analysis or visualization  is needed then it makes more sense to use a paid tool/feature.

### SQLDIFF and 4111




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
***

***
