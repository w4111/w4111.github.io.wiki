Valentina  vgs2114
Zian Xu zx2514
Elif Sakalli es3951
Ella Mihailoff em3772

# Ibis - the portable Python dataframe library
“Ibis defines a Python dataframe API that executes on any query engine – the frontend for any backend data platform, with nearly 20 backends today. This allows Ibis to have excellent performance – as good as the backend it is connected to – with a consistent user experience” https://ibis-project.org/why

## Why: Problems with SQL or Traditional Tools
1. Unified Abstraction Across Backends  
SQL syntax and capabilities vary across databases (e.g., PostgreSQL, MySQL, Oracle). Developers must write custom queries for each backend, increasing complexity and redundancy. No standard way to interact with multiple backends in a unified manner leads to fragmented workflows.  
2. Performance and Scalability  
Writing performant SQL queries for large datasets often requires intimate knowledge of database internals (e.g., indexing, partitioning). For distributed systems like Spark, SQL lacks native scalability optimizations. Scaling computations while ensuring efficiency is non-trivial and requires manual intervention.  
3. Pythonic Interface  
SQL's string-based, declarative nature can feel unnatural for Python developers, making it harder to integrate with Python workflows. Debugging SQL queries is also less intuitive than Pythonic debugging methods. The gap between Python and SQL ecosystems forces developers to switch contexts frequently, reducing productivity.  
4. Portability  
SQL queries written for one database often cannot run on another due to syntax differences or unsupported features. Migrating workflows between systems requires substantial rewriting. Lack of portability introduces vendor lock-in and hinders flexibility in choosing storage systems.  
5. Bridging Analytics and Development  
Analysts primarily use SQL, while developers use Python. Transitioning from SQL-heavy environments to development workflows often involves redundant work, such as translating queries into Python-based logic. Collaboration between analysts and developers is inefficient due to disparate tools and languages.  
## What: Challenges in SQL or Traditional Data Processing  
1. Backend Integration  
SQL tools are tied to specific backends, requiring separate client libraries and connection management for each system. Managing multiple integrations increases setup complexity and development time.  
2. High-Level API for Data Manipulation  
SQL lacks expressive, high-level constructs for operations like joins or aggregations in a Pythonic way. These constructs are verbose and error-prone when dealing with complex logic. SQL's verbosity for advanced manipulations slows down development and increases errors.  
3. Deferred Execution  
SQL queries execute immediately, limiting the ability to build, optimize, and debug complex workflows incrementally. Immediate execution prevents iterative development and introduces inefficiencies in query optimization.  
4. Backend-Specific Optimization  
SQL optimizations require deep understanding of backend-specific capabilities (e.g., indexes, caching). Generic SQL queries often fail to leverage these optimizations effectively. Writing performant SQL queries is backend-specific and not intuitive.  
5. Interoperability with Python Ecosystem  
SQL operates in isolation from Python libraries like Pandas, requiring manual data transfers and format conversions. Switching between SQL and Python workflows creates friction and increases the risk of errors.  
## How: Problems with SQL and Manual Approaches 
 1. Backend-Agnostic API  
SQL doesn't offer a way to write backend-independent queries; even SQL standards like ANSI-SQL are inconsistently implemented. Developers must rewrite queries for each backend, wasting time and resources.  
2. Push-Down Computation  
In Python workflows, large datasets are often fetched into memory for processing, causing performance bottlenecks. SQL queries lack an explicit mechanism to push down computations to the database dynamically. Manual management of computation location increases latency and resource usage.  
3. Performance Optimization  
SQL optimization requires detailed backend knowledge (e.g., query plans, indexes). Generic queries often perform poorly due to lack of tuning. Optimizing SQL queries for performance is time-consuming and error-prone.  
4. Consistent User Experience  
SQL debugging and error handling vary significantly across databases, requiring developers to adapt to different environments. Inconsistent behavior between systems adds overhead for users switching backends.  




## How does the technology solve the problem?    
    
Ibis provides a unified Python dataframe API that abstracts the backend-specific query languages and APIs. Here's how it addresses the issues:    
**Backend-Agnostic API**: Ibis defines a common API that users can interact with, regardless of the underlying backend. This means users can perform operations without learning multiple query languages or backend-specific APIs, streamlining workflows across different systems.    
**Push-Down Computation**: Instead of transferring data to the local environment for processing (as with pandas), Ibis translates Python dataframe operations into backend-native queries. This approach ensures computations are executed directly on the backend, leveraging its full power and minimizing data transfer.    
**Performance Optimization**: By executing computation on the backend, Ibis achieves performance that matches the capabilities of the connected backend. For example, connecting Ibis to a distributed engine like Apache Spark enables distributed computation without additional code changes.    
**Consistent User Experience**: With support for nearly 20 backends, Ibis provides a consistent API, allowing developers to write code that can easily switch between systems without requiring extensive modifications.
![newplot (1)](https://github.com/user-attachments/assets/443870d2-581b-4aa6-9b5b-868ddc6a84f9)


## Alternatives and What Makes Ibis Unique
What are the alternatives, and what are the pros and cons of the technology compared with alternatives? (what makes it unique?) - Ella 
Alternatives
Pandas 
Polars 
Dask DataFrame 
Vaex
## Why Ibis? The Pros and Cons of Alternatives Compared to Ibis 
Pandas: a Python library used for data manipulation and analysis 
Pros compared to Ibis: 
API: Comprehensive functionality for in-memory data manipulation, with many community-driven extensions
Easy to use: Syntax is simple and easy for beginners to pick up 
Easily integrates with other Python libraries 
Cons compared to Ibis:
Scalability is limited: Pandas loads the data set into the computer's memory, and while this works well for small to medium scale data, it can become difficult for very large datasets 
What makes Ibis unique Ibis interacts directly with backends like SQL databases, which are designed to handle large datasets efficiently, which avoids needing to load all of the data into memory at once 
No native multi-backend support: Pandas operates on local CSV files, Excel sheets, or in-memory data structures, meaning that if you wanted to switch from working with a CSV file to a database or a cloud based data system, you would have to significantly change your code.  
What makes Ibis unique: Ibis provides a single API that works across various backends, like DuckDB, PostgreSQL, BigQuery, allowing you to write code once and run it on different systems without needing to make significant changes
Local-only execution: Pandas data operations are processed on your local machine, meaning it works only on the data stored locally on RAM or disk. This becomes a problem when datasets are stored somewhere else like in a database or a cloud storage system because getting the data to transfer locally can be inefficient or not even possible for very large datasets
What makes Ibis unique: Ibis lets you execute data manipulation directly on remote systems. For example, say you’re using BigQuery, Ibis will translate your operations into SQL and executed directly in BigQuery's cloud environment, so that you don’t need to move any data locally
Dask DataFrame: A parallelized implementation of Pandas, meant for processing large tabular data & larger than memory data sets 
Pros compared to Ibis: 
Dask DataFrame uses the same API as Pandas and because it's all in Python, it’s straightforward and easy for beginners 
Can handle datasets larger than the available memory by using out-of-core processing, meaning the system processes data in smaller chunks as needed 
Works well with cluster-computing frameworks
Cons compared to Ibis: 
Dask is focused more on scalability within its own ecosystem, meaning the user has to follow Dask specific ways of doing things and it doesn’t provide the user with single interface to work with different types of data systems 
What makes Ibis unique: Ibis combines backend abstraction with SQL integration, offering portability across systems
For distributed execution, it requires additional setup 
What makes Ibis unique: allows for seamless transition between backends

## Connection Between Ibis and COMS 4111 
Ibis relates to key database concepts covered in COMS 4111, particularly data modeling, query optimization, and database APIs, which emphasize how modern tools bridge abstraction gaps between users and database backends. Here are the most relevant connections:


1. Query Abstraction and APIs
Lecture Connection: In the lecture on database APIs we discussed how applications interface with DBMS engines through abstractions like DBAPI and ORMs to simplify operations and unify interactions across multiple database systems​.
Ibis Relevance: Ibis provides a Python-based dataframe API that abstracts SQL-like operations into a uniform programming interface, connecting seamlessly to backends like DuckDB, PostgreSQL, and BigQuery. This abstraction aligns with the need for a unified API layer that supports multiple database types and systems, mirroring concepts like embedded SQL and DBAPIs​.
​
2. Query Optimization
Lecture Connection: Query optimization, as discussed in Lecture 9, focuses on how DBMSs evaluate SQL queries through optimized execution plans, including methods like predicate pushdown and join optimizations​.
Ibis Relevance: Ibis translates Python dataframe operations into SQL queries executed directly on the backend, leveraging query optimizers of the connected databases. For example, when using BigQuery, Ibis pushes filters and computations down to the database, avoiding redundant data transfers and improving performance. This aligns with optimization techniques like reducing unnecessary joins or applying predicates early in query plans​.


3. Normalization and Schema Refinement
Lecture Connection: Data normalization (Lecture 7) reduces redundancy and avoids anomalies, with schema refinement ensuring logical consistency​.
Ibis Relevance: While Ibis operates at the query level rather than schema design, its capability to interact with normalized relational data through abstract APIs ensures consistent querying across normalized backends. This aligns with the course's emphasis on designing applications that avoid redundancy while maintaining flexibility.


4. Declarative Programming in Relational Algebra
Lecture Connection: The relational algebra foundation (Lecture 4) and its mapping to SQL explain how declarative programming simplifies data operations and encourages logical data manipulation​.
Ibis Relevance: Ibis functions as a declarative API that abstracts the complexities of relational algebra into Python syntax. Operations like filtering (filter), projecting (select), and joining (join) are directly mapped to underlying relational database operations, demonstrating practical applications of the lecture's concepts.


5. Physical Design and Storage Optimization
Lecture Connection: Lectures on physical database design and storage discuss indexing, memory usage, and efficient access methods to optimize database performance​.
Ibis Relevance: Ibis relies on the storage and indexing efficiencies of its backends (e.g., DuckDB for local execution or BigQuery for distributed systems). Its approach of pushing execution to the backend aligns with lecture discussions on minimizing in-memory computations and leveraging backend optimizations​.

## Tutorial
Why Is Ibis Easier to Use Than Raw SQL?
Pythonic Syntax for SQL-Like Queries
Ibis provides a clean Python interface for querying the schema. For example, finding restaurants without a user's allergens becomes straightforward:
We can avoid nested subqueries and write the logic naturally in Python, reducing errors and improving readability.

We will use queries from our project 1 part 2 to illustrate this: 
Instead of constructing a raw SQL query like:

