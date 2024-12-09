# FOLLOW THIS TEMPLATE BY COPYING IT INTO YOUR OWN PAGE

Up to five students can be part of a team that contributes to a page. List the UNI and names of your team members, and what each person contributed in sufficient detail that the staff can identify your contributions.

ew2493 Eugene Wu
wrote the template
ab1234 Alagash Brew
Wrote the problem, alternatives, and relationship with 4111
yz9876 Yats Zee
clarified second step in tutorial with a code snippet
Name of the Technology/Tool
## The Problem and Solution
## Explain the problem that it solves.
## How does the technology solve the problem?
## What are the alternatives, and what are the pros and cons of the technology compared with alternatives? (what makes it unique?)
## How it relates to concpts from 4111.
### NOTE: illustrating the relationship with concepts from this class IS BY FAR THE MOST IMPORTANT ASPECT of this extra credit assignment
### Remember, the more detailed and thorough you contrast the technology with the topics in class the better. We've discussed the relational model, constraints, SQL features, transactions, query execution and optimization, and recovery. Pick a subset of topics to really dive deep and compare and contrast the similarities and differences between our discussion in class and the technology.

## Tutorial
Note: Installation is less relevant than a tutorial highlighting the main concepts as they relate to 4111.

## Example
Construct and describe a compelling example for the technology that is motivated by one member's project 1 application. The example and tutorial must be original.

## Tutorial
### Getting Started
First sign up for a free account on MotherDuck. With this account you will have access to MotherDuck UI and their services. After creating an account, you need to go to your settings, and get your API token. This is required when connecting to MotherDuck

### Methods
You can utilize MotherDuck's services through methods:
1. The DuckDB CLI using SQL and DuckDB directly.
2. MotherDuck UI 
3. Python

We will focus on Python but we will quickly go over MotherDuck UI

### MotherDuck UI
MotherDuck UI is an online interface for you to quickly view attached databases and make use of MotherDuck's quick analysis of queries. 

The interface is split into three sections:
- The left hand side shows you the databases you have attached and the tables within them.
- In the central section you can write and execute SQL code (akin to Google Collab). The interface will also suggest corrections if your code fails
- The right hand side allows you to quickly parse through you query results.
	- For example, querying a table will give you the columns, the number of occurrences of values in those columns
	- Performing queries like average on table will show the distribution of data across the relevant column. The results will also include relevant calculations. In this instance, it will return the max, min, median, the quartiles and standard deviation.

#### Loading Data
We can use the same methods as in DuckDB to load data into MotherDuck. For example, we can load "iowa.csv" by running the command in a cell in MotherDuck UI.

```
CREATE DATABASE IF NOT EXISTS tutorial_db;
USE tutorial_db;

CREATE OR REPLACE TABLE iowa AS SELECT * FROM read_csv_auto(['iowa.csv']);
```

![Pasted image 20241208181140](https://github.com/user-attachments/assets/8d61dc79-a895-45c6-9f77-4de024160c50)

### Python

#### Install DuckDB
If you do not already have DuckDB on your system please use pip install it

#### Connecting to MotherDuck
Before we are able to make use of MotherDuck's services we need to connect and authenticate with MotherDuck using our API token.

```
import duckdb

api_token = "token_here"

# init MotherDuck connection
con = duckdb.connect(f"md:?motherduck_token={api_token}")

con.close()
```

#### Executing SQL
We can use either:

```
con.execute(""" SQL HERE """)
```

or

```
con.sql(" SQL HERE ")
```

The second option has useful attributes such as the show() function which display query results in the terminal


#### Performing Analytical Queries

##### Loading Data

We will use sales.csv and items.csv for our database. We create new database called production_db and create two tables: sales and items.

```
import duckdb

api_token = "token_here"

con = duckdb.connect(f"md:?motherduck_token={api_token}")
  
# create new database
con.sql("CREATE DATABASE IF NOT EXISTS production_db")

# switch to production_db
con.sql("Use production_db")

# filepaths
sales_fp = "../Databases/sales.csv"
items_fp = "../Databases/items.csv"

# create tables
con.sql(f"CREATE OR REPLACE TABLE sales AS SELECT * FROM read_csv_auto(['{sales_fp}']);")

con.sql(f"CREATE OR REPLACE TABLE items AS SELECT * FROM read_csv_auto(['{items_fp}']);")

con.sql("SHOW TABLES").show()

con.close()
```

##### Querying

We will use an example from hw3. We will consider the `family` attribute in `items`. We compute the mean of unit_sales for $\sigma_{family=value}$ and $\sigma_{family\ne value}$ for each `family`.

```
import duckdb

api_token = "token_here"

# init MotherDuck connection
con = duckdb.connect(f"md:?motherduck_token={api_token}")

# create new database
con.sql("CREATE DATABASE IF NOT EXISTS production_db")

# switch to production_db
con.sql("Use production_db")

# filepaths
sales_fp = "../Databases/sales.csv"
items_fp = "../Databases/items.csv"

# create tables
con.sql(f"CREATE OR REPLACE TABLE sales AS SELECT * FROM read_csv_auto(['{sales_fp}']);")
con.sql(f"CREATE OR REPLACE TABLE items AS SELECT * FROM read_csv_auto(['{items_fp}']);")

con.sql("SHOW TABLES").show()

# query
q = """ create or replace table mat_suff_stat as
with total as (
    select 
        count(unit_sales) as TC,
        sum(unit_sales) as TS,
        sum(unit_sales * unit_sales) as TQ
    from sales join items on sales.item_nbr = items.item_nbr
),
family_stats as (
    select family, sum(unit_sales) as s, count(unit_sales) as c, sum(unit_sales * unit_sales) as Q
    from sales join items on sales.item_nbr = items.item_nbr
    group by family
)
select family, s, c, Q, TC, TS, TQ
from total, family_stats;

select family, 
s/c as mean_equal, 
(TS - s)/(TC - c) as mean_nequal
from mat_suff_stat """

# execute and show result of query
con.sql(q).show()

con.close()
```

Note that MotherDuck in the background decides whether to perform the task on their end or locally on your machine. In this instance, Motherduck will decide to perform all task remotely. 


#### Working with multiple databases on different machines

Say you have on database in stored in the cloud using of the cloud storage services or MotherDuck and you have another database that is local to your machine.  Let's say you need to perform queries on both these databases at the same time. MotherDuck helps us out with this task by allowing us to either attach our local databases to our MotherDuck connection or vice versa

Let us create a new database called remote_db on MotherDuck and another local databases called local_db. We are going to attach the local database to MotherDuck

```
import duckdb

api_token = "token_here"

# init MotherDuck connection
con = duckdb.connect(f"md:?motherduck_token={api_token}")

# filepaths
sales_fp = "../Databases/sales.csv"
items_fp = "../Databases/items.csv"

# create new database on MotherDuck
con.sql("CREATE DATABASE IF NOT EXISTS remote_db")

# switch to remote_db
con.sql("Use remote_db")

# create sales table in remote_db
con.sql(f"CREATE OR REPLACE TABLE sales AS SELECT * FROM read_csv_auto(['{sales_fp}']);")

# create local database 
con.sql("ATTACH 'local_db.duckdb'")

# switch to local_db
con.sql("Use local_db")

# create table in local_db
con.sql(f"CREATE OR REPLACE TABLE items AS SELECT * FROM read_csv_auto(['{items_fp}']);")
```

Now we perform the same query as we did earlier using both databases. However, we do need to identify the database we are refering to. Therefore,  we write "remote_db.sales" instead of just "sales" in query. When can keep "items" as is because we are currently switched on to the local database where the items table lives.

```
# query
q = """ create or replace table mat_suff_stat as
with total as (
    select 
        count(unit_sales) as TC,
        sum(unit_sales) as TS,
        sum(unit_sales * unit_sales) as TQ
    from remote_db.sales join items on remote_db.sales.item_nbr = items.item_nbr
),
family_stats as (
    select family, sum(unit_sales) as s, count(unit_sales) as c, sum(unit_sales * unit_sales) as Q
    from remote_db.sales join items on remote_db.sales.item_nbr = items.item_nbr
    group by family
)
select family, s, c, Q, TC, TS, TQ
from total, family_stats;

select family, 
s/c as mean_equal, 
(TS - s)/(TC - c) as mean_nequal
from mat_suff_stat """

# execute and show result of query
con.sql(q).show()


con.sql("SHOW DATABASES").show()

con.close()
```

We are working with multiple databases and delegating where the processing should be done to MotherDuck. 

It is not just between databases on MotherDuck and local databases where we can do this. MotherDuck also supports connecting to AWS. Thus, you can perform queries on table stored in AWS, another on MotherDuck and another locally all at the same time.  








