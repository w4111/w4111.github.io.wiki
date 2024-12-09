Up to five students can be part of a team that contributes to a page.
List the UNI and names of your team members, and what each person contributed in sufficient detail that the staff can identify your contributions.



## Polars

* khs2133 Kezia Setokusumo
  * Effectively compared and contrasted alternatives to Polars. 
  * Highlighted how Polars is analogous to or opposite from varying database management themes.
  * Furthermore, she formatted the wiki page and implemented background on Polars.

* bcd2136 Brian Donovan
  * Explained how Polars is a great technology and solves the problem of performance slow down and memory inefficiency. 
  * Also, Brian created a cool tutorial on how to use Polars. 
  * Additionally, Brian explained how this DataFrame library relates to COMS 4111.


***

### Polars Solves the Problem of Making Your Queries Run Faster



### What is Polars?
Polars delivers a DataFrame library that optimizes queries for efficient memory space, processes datasets of sizes larger than available RAM and follows a strict schema. Additionally, Polars' core uses Rust programming language, enabling more control over query engine performance aspects. Given all its characteristics, Polars' primary offering is its ability to conduct optimal out-of-memory data processing for high-performance applications.

### How is Polars efficient?
* Polars aids with faster execution times during traditional data processing, and the effects are seen more greatly for larger datasets. 
* Polars achieves this through lazy evaluation, multi-threading, and a columnar data storage format. 

### Explain the problem that it solves.
Polars aids in solving the problem of performance slowdown and memory inefficiency when handling larger and larger datasets. These performance slowdowns happen as computational bottlenecks emerge and memory consumption increases. This results in challenges within big data analysis and increases the time and challenge to process big data sets efficiently. 

### How does the technology solve the problem?
Polars solves and addresses performance slowdowns and memory inefficiency through several key features:

**1.Columnar Data Structure**

Polars utilizes an arrow-based columnar memory layout, which is a fancy way to say the data is stored column by column. This leads to better compression as data within the same column is stored are often of the same type. This is compared to the traditional row-by-row layouts, making it harder to compress as rows may have data of different types. Additionally, the operations of the database can be vectorized leading to improved computational efficiency. Specifically, Apache Arrow is utilized here to process queries in a vectorized manner.

**2.Lazy Execution**

Polars utilizes lazy execution, allowing computations to be deferred until a result is required. Operations can then be deferred and optimized collectively reducing unnecessary computations and enhancing performance, as multiple operations can be combined and optimized as a single execution plan, avoiding intermediate computations which can lead to redundancy. Users can trigger execution explicitly as well with Polars command (such as .collect()). 

**3.Multi-Threading**

Multi-Threading is a methodology to execute tasks in parallel and is well utilized by Polars. By executing tasks in parallel, CPU utilization is maximized, especially for complex computations, allowing for scalability with larger datasets. The multithreading is done by dividing tasks into smaller chunks and each subset for the task can be processed by a different thread, and this step is also referred to as parallelization. These threads are then gathered into a thread pool, a collection of executions, which can be reused for multiple tasks, and reduces redundancy as well.


***

### What are possible Alternatives to Polars?
Some common alternatives to Polars include DuckDB and Modin:

**1. DuckDB**
* Overview: DuckDB is an analytical database management system that performs complex queries on large datasets.
* Notable features
  * Persists data on a single file, promoting ease of use and sharing
  * Stores data by columns (columnar storage) so that it's optimal for tasks like aggregation, filtering, and sorting
* Performance: DuckDB processes data in batches at a time for efficient analytics. DuckDB is also compatible with in-memory data, making it ideal for real-time interactions.
* Use cases:
  * Conducting SQL queries on data files without a database server
  * Processing and executing analytical queries on large amounts of data


**2. Modin**
* Overview: Modin delivers a highly scalable DataFrame library that leverages parallelism, executing various operations simultaneously for improved performance.
* Notable features
  * Ease of use by replacing `import pandas` with `import modin.pandas`
  * Handles larger-than-memory operations
* Performance: Due to its features, Modin works well across distributed systems and is more efficient for operations that require parallelism.
* Use cases:
  * Processing larger datasets through distribution across clusters
  * Pandas-like use but with enhanced performance and larger datasets

In comparison to DuckDB and Modin, Polars comes with several advantages:
* Polars is built with Rust programming language, which promotes better memory safety and efficient performance.
* Polars uses columnar storage like DuckDB, but Polars uniquely combines lazy evaluation, which avoids repeated assessment and allows for better resource allocation. Conversely, Modin uses row-based operations.
* The Apache Arrow columnar data format and Rust language makes Polars highly memory-efficient. DuckDB may encounter memory issues when frequently manipulating data, and Modin uses backends, which can introduce overheads.

DuckDB and Modin may be more suitable options under different circumstances. DuckDB is preferable for SQL-heavy workflows that perform queries directly on large disk files. Modin is ideal for spreading operations across clusters and as a straightforward but more powerful substitute for Pandas.

***

### Polars and DBMS concepts
Polars has become a powerful tool, given its integration of several important database management concepts: 

**Polars Relates to Relational Algebra** 
* **Filtering:** Similar to the `SELECT` and `WHERE` clauses in SQL, Polars can filter rows based on specified conditions.  
* **Joining:** Polars can join multiple DataFrames, analogous to performing `JOIN` operations on tables in a relational database.  
* **Selecting Columns:** Polars allows the projection of specific columns, mirroring the `SELECT` operation in SQL that returns only desired attributes.

**Polars Still Relies on Schema Enforcement**  
* **Fixed Data Types:** Each column in a Polars DataFrame has a defined data type, ensuring type consistency.  
* **Integrity Constraints:** While Polars does not enforce advanced relational integrity constraints (such as primary keys, foreign keys, or unique constraints), its strict column typing ensures that data remains consistent at a fundamental level.

### Lazy Evaluation and Query Optimization

* **Reordering of Operations:** Similar to a DBMS query optimizer, Polars can rearrange the logical plan of transformations to reduce unnecessary computations.  
* **Performance Enhancements:** By pushing filters down before expensive operations (such as joins) or eliminating redundant steps, Polars optimizes query performance in a manner conceptually similar to a database optimizer.

It's important to note that certain aspects of DBMS are still absent from Polars, such as the ability to perform multiple user transactions, ACID compliance, and data persistence. The gap between DBMS and Polars is mainly because Polars supports in-memory tasks. We can better understand why the two differ by explaining how DBMS and Polars maintain (or don't) persistence.

#### Polars
* Data is retrieved from external files, and subsequent calculations or transformations are done in-memory
* Outputs can be exported to files, but they are not stored on a disk
* Polars performs well for data processing but not data storage, making it suboptimal for persistence

#### DBMS
* A DBMS can use tables or relational databases to store data on disks
* As data persists on the disk, the DBMS can execute recovery or indexing procedures in the future
* Closing the program will not cause data results to be lost, maintaining persistence

***

### Tutorial of Polars and its Amazing Features Yay!

#### Tutorial
[Link To Google Collab Code to Follow Along](https://colab.research.google.com/drive/1K7CeqhxKC6KM6nP8n1JKcQPB0OS5zL6v?usp=sharing)

[Link to Polars Titantic Tutorial](https://www.loom.com/share/d452c3031f5342d2a6b5108f0bd40acc?utm_medium=email&_hsenc=p2ANqtz-_Wh57HOfaHx8m59yrbLEhYAHVY_F_USVXVPTstLkv9HU20ncx98FcTArLgAj-rgQ5uPFNNnM1Y_slVVWEujc4eco07Ww&_hsmi=308548805&utm_content=308548805&utm_source=hs_email)

***


**References**

All information discussed above was collected from the following sources:

*[Polars Documentation](https://docs.pola.rs/)*

*[Polars Datacamp Guide](https://www.datacamp.com/blog/an-introduction-to-polars-python-s-tool-for-large-scale-data-analysis)*

*[DuckDB Documentation](https://duckdb.org/docs/)*

*[Modin Documentation](https://modin.readthedocs.io/en/latest/)*