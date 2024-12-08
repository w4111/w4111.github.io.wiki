**FOLLOW THIS TEMPLATE BY COPYING IT INTO YOUR OWN PAGE**

Up to five students can be part of a team that contributes to a page.
List the UNI and names of your team members, and what each person contributed in sufficient detail that the staff can identify your contributions.

* jk4864 Jeewon Kim
  * wrote the template  and clarified second step in tutorial with a code snippet
* sk3394 Syklar jung
  * Wrote the problem, alternatives, and relationship with 4111


## MonetDB - Column-store database management system

### The Problem and Solution

## 1. The Problem MonetDB Addresses

Traditional row-based storage systems (e.g., MySQL, SQLite) read all columns of a row even if only a subset of columns is required for a query. For instance, if we only need two columns out of ten, a row-store will still read all ten, resulting in up to five times more data being processed than necessary. This inefficiency becomes more pronounced as the volume of data grows. By analogy, consider a scenario involving nested loop joins (NLJ)[from Lecture]: a row-based execution might require reading m + m*n units of data, while a column-oriented approach might reduce it to roughly m + m*(n/5) if only one-fifth of the columns are needed. Although other column-store systems exist—DuckDB, for example—DuckDB currently shines mainly at small to medium scales. It still faces challenges in parallel processing and may struggle to maintain top performance at large data warehouse scales.


## 2. How MonetDB Solves the Problem

content

## 3. Alternatives and Comparative Pros & Cons

content

### Tutorial

**Note: Installation is less relevant than a tutorial highlighting the main concepts as they relate to 4111.**

#### Example

Construct and describe a compelling example for the technology that is motivated by one member's project 1 application. The example and tutorial must be original.

#### Tutorial

Write a short tutorial on how to use the technology to solve the example.  It may help to link to a working example (github repo or colab notebook), or a Loom tutorial video.