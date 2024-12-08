* er2788 Emanuela Romanó - project owner

## Steampipe

### The Problem and Solution

**1 - WHAT PROBLEM DOES STEAMPIPE SOLVE?**

  Steampipe streamlines the retrieval and analysis of data across cloud services and APIs. Traditionally, the process of obtaining information from various cloud platforms, SaaS applications, and other services would require access to multiple APIs, each with its own documentation and data formats.
 
 The problems it solves include:
 - **Data Fragmentation Across Platforms:**
Resources are spread across multiple platforms, each with its own APIs, CLIs, or dashboards, making it more difficult and time consuming to retrieve data​. Indeed, traditionally, the process of obtaining information from various cloud platforms, SaaS applications, and other services would require access to multiple APIs, each with its own documentation and data formats.

 - **Inefficiency in Data Access:**
Retrieving resource information involves crafting REST API calls, deciphering responses, or managing various CLIs, which can require different syntaxes​.
 - **Limited Unified Insights:**
Existing tools are often siloed or limited to specific ecosystems (e.g., Kubernetes-only solutions), restricting a more holistic view​.




**2 - HOW DOES STEAMPIPE SOLVE THE PROBLEM?**

 Steampipe solves these issues by:
 - **Unified SQL-based Querying:**
It abstracts platform-specific APIs and provides a SQL interface to query resources across multiple platforms, enabling a consistent and efficient way to fetch data​​.
 - **Wide Scope Through Plugins:**
Over 140 plugins allow integration with diverse platforms, from cloud services to SaaS tools like GitHub and Slack​​.
 - **Relational Representation of Resources:**
Resources are represented as tables in a PostgreSQL or SQLite database, making them easy to query, join, and aggregate​​.
 - **Flexibility with Data Outputs:**
Outputs are available in various formats (e.g., JSON, CSV, relational views), allowing compatibility with automation tools and Business Intelligence  dashboards​​.
 - **Caching and Performance Enhancements:**
Data caching for 15 minutes reduces repetitive API calls, improving query response times​. After the plugins have made API calls to the data sources, the results are then stored into Postgres as ephemeral tables.
 - **Cross-Platform Data Combination:**
Allows joining and aggregating data from multiple clouds and tools within a single query​. Data sources that it can query include:  
    - Cloud providers like AWS, Azure, Oracle Cloud  
    - Structured files like CSV, YML, and Terraform  
    - Network services like DNS and HTTP  
    - Cloud-based services like GitHub, Salesforce, and ServiceNow

  
**3 - WHAT ARE ALTERNATIVES, AND WHAT ARE THE PROS AND CONS OF STEAMPIPE VS ALTERNATIVES?**

  Alternative technologies include:
 - **Clusterpedia**:
Designed specifically for managing Kubernetes clusters.
 - **Platform-Specific Tools**:
AWS CLI, Azure CLI, Google Cloud SDK for querying resources.
 - **Custom Scripts and SDKs**:
Write scripts or use SDKs to interact with specific APIs.

 Pros and Cons of Alternatives & Steampipe:

<table>
  <thead>
    <tr>
      <th><strong>Feature</strong></th>
      <th><strong>Steampipe</strong></th>
      <th><strong>Clusterpedia</strong></th>
      <th><strong>Custom Scripts/SDKs</strong></th>
      <th><strong>Platform-Specific Tools</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Scope</strong></td>
      <td>Broad, multi-platform</td>
      <td>Limited to Kubernetes</td>
      <td>Customizable, but platform-specific</td>
      <td>Limited to one platform</td>
    </tr>
    <tr>
      <td><strong>Ease of Use</strong></td>
      <td>SQL-based, easy for most users</td>
      <td>Kubernetes API familiar to K8s users</td>
      <td>Requires programming skills</td>
      <td>Typically CLI/UI, limited SQL support</td>
    </tr>
    <tr>
      <td><strong>Performance</strong></td>
      <td>Slower for large setups, real-time pulling</td>
      <td>Faster with proactive data collection</td>
      <td>Dependent on implementation</td>
      <td>High for specific use cases, but limited scalability</td>
    </tr>
    <tr>
      <td><strong>Historical Insights</strong></td>
      <td>Limited</td>
      <td>Comprehensive for Kubernetes events</td>
      <td>Manual setup required</td>
      <td>Rarely supports historical data</td>
    </tr>
    <tr>
      <td><strong>Extensibility</strong></td>
      <td>Custom plugins available</td>
      <td>Limited</td>
      <td>Fully flexible but requires effort</td>
      <td>Limited to platform features</td>
    </tr>
  </tbody>
</table>


<br>


**4 - HOW DOES IT RELATE TO THE CONCEPT OF SQL FEATURES FROM 4111?**

We look at how Steampipe relates to the concept of SQL Features and answer this question by looking at 6 different aspects:
- Core Functionality
- Data Interaction
- Performance
- Extensibility
- Historical and Real-Time Data
- Use Cases

<table>
    <thead><tr></tr></thead>
    <tr>
        <th colspan="3"">CORE FUNCTIONALITY</th>
    </tr>
    <thead><tr></tr></thead>
    <thead>
    <tr>
        <th>Aspect</th>
        <th>SQL Query</th>
        <th>Steampipe</th>
    </tr>
    </thead>
    <tr>
        <th>Purpose</th>
        <td>Structured Query Language for interacting with relational databases.</td>
        <td>Provides a unified interface to query diverse platforms (clouds, Kubernetes, SaaS) via SQL.</td>
    </tr>
    <tr>
        <th>Data Source</th>
        <td>Queries structured data in relational database tables.</td>
        <td>Queries live data from APIs of various platforms, treating them as SQL tables.</td>
    </tr>
    <tr>
        <th>Data Type Management</th>
        <td>Handles relational data natively.</td>
        <td>Converts API responses into relational formats (e.g., PostgreSQL tables).</td>
    </tr>
</table>
<br>

<table>
    <thead><tr></tr></thead>
    <tbody>
        <tr>
            <th colspan="3"">DATA INTERACTION</th>
        </tr>
    </tbody>
    <thead><tr></tr></thead>
    <thead>
        <tr>
            <th>Aspect</th>
            <th><strong>SQL Query</strong></th>
            <th><strong>Steampipe</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Data Retrieval</strong></td>
            <td>Queries directly stored data in a database.</td>
            <td>Pulls data on-demand from APIs, optionally caching results for efficiency.</td>
        </tr>
        <tr>
            <td><strong>Query Syntax</strong></td>
            <td>Standard SQL syntax for filtering, joining, and aggregating.</td>
            <td>Extends SQL to allow querying API-translated schemas, such as Kubernetes pods or AWS instances.</td>
        </tr>
        <tr>
            <td><strong>Schema Definition</strong></td>
            <td>Pre-defined schema with fixed columns and data types.</td>
            <td>Dynamically generated schema based on API responses; uses JSONB for nested data.</td>
        </tr>
        <tr>
            <td><strong>Cross-Source Joins</strong></td>
            <td>Operates within a single database system.</td>
            <td>Allows joins across multiple platforms (e.g., AWS + Azure resources).</td>
        </tr>
    </tbody>
</table>
<br>

<table>
    <thead><tr></tr></thead>
    <tbody>
        <tr>
            <th colspan="3"">PERFORMANCE</th>
        </tr>
    </tbody>
    <thead><tr></tr></thead>
    <thead>
        <tr>
            <th>Aspect</th>
            <th><strong>SQL Query</strong></th>
            <th><strong>Steampipe</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Speed</strong></td>
            <td>Optimized for high-speed data retrieval from indexed tables.</td>
            <td>Dependent on API response times; caching mitigates delays but may lead to stale data.</td>
        </tr>
        <tr>
            <td><strong>Data Volume</strong></td>
            <td>Efficiently handles large datasets via indexing and query optimization.</td>
            <td>Limited by API and real-time retrieval constraints; not designed for high-throughput datasets.</td>
        </tr>
        <tr>
            <td><strong>Scalability</strong></td>
            <td>Scales well with large databases and distributed database systems.</td>
            <td>Performance can degrade significantly with large-scale multi-platform queries.</td>
        </tr>
    </tbody>
</table>
<br>

<table>
  <thead><tr></tr></thead>
    <tbody>
        <tr>
            <th colspan="3"">EXTENSIBILITY</th>
        </tr>
    </tbody>
  <thead><tr></tr></thead>
  <thead>
    <tr>
      <th>Aspect</th>
      <th><strong>SQL Query</strong></th>
      <th><strong>Steampipe</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Custom Queries</strong></td>
      <td>Supports complex query construction (CTEs, subqueries, window functions).</td>
      <td>Supports SQL features, but JSONB fields complicate querying deeply nested API responses.</td>
    </tr>
    <tr>
      <td><strong>Plugin/Integration</strong></td>
      <td>Relies on standard database extensions for custom functionality.</td>
      <td>Relies on plugins to connect to new platforms or add new data sources.</td>
    </tr>
    <tr>
      <td><strong>Data Transformation</strong></td>
      <td>Transformation via SQL functions (e.g., <code>CASE</code>, <code>CAST</code>, etc.).</td>
      <td>Includes transformations, but JSON handling can add complexity.</td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead><tr></tr></thead>
    <tbody>
        <tr>
            <th colspan="3"">HISTORICAL AND REAL-TIME DATA</th>
        </tr>
    </tbody>
  <thead><tr></tr></thead>
  <thead>
    <tr>
      <th>Aspect</th>
      <th><strong>SQL Query</strong></th>
      <th><strong>Steampipe</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Historical Data</strong></td>
      <td>Naturally maintains historical data through transactional logging.</td>
      <td>Does not natively support history; requires external caching or snapshots.</td>
    </tr>
    <tr>
      <td><strong>Real-Time Queries</strong></td>
      <td>Not inherently real-time unless paired with streaming technologies (e.g., Kafka).</td>
      <td>Retrieves real-time data directly from APIs on-demand.</td>
    </tr>
  </tbody>
</table>
<br>

<table>
  <thead><tr></tr></thead>
    <tbody>
        <tr>
            <th colspan="3"">USE CASES</th>
        </tr>
    </tbody>
  <thead><tr></tr></thead>
  <thead>
    <tr>
      <th>Aspect</th>
      <th><strong>SQL Query</strong></th>
      <th><strong>Steampipe</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Primary Use</strong></td>
      <td>Data retrieval, analysis, and manipulation within a structured database.</td>
      <td>Monitoring, reporting, and aggregating metadata across multiple platforms.</td>
    </tr>
    <tr>
      <td><strong>Automation</strong></td>
      <td>Frequently integrated into ETL pipelines or dashboards (e.g., Tableau, Power BI).</td>
      <td>Ideal for on-demand reporting and auditing; less suited for large-scale ETL workflows.</td>
    </tr>
    <tr>
      <td><strong>User Base</strong></td>
      <td>Database administrators, analysts, developers.</td>
      <td>Cloud operators, platform engineers, DevOps teams.</td>
    </tr>
  </tbody>
</table>



### Tutorial - Using Steampipe for Doctor Application

#### Example

For project 1, my teammate and I built an application for use in a hospital, which allows patients to book appointments with doctors for storing medical information of patients. The flask application frontend was deployed in GCP. Over the lifespan of my application, I might want to query the GCP instance to ensure it's running. I can do that with Steampipe.

#### Tutorial

1. Ensure gcloud is setup and connected to the GCP instance.
<br>
Then, in the terminal:
<br>
2. Install steampipe: `brew install turbot/tap/steampipe`
3. Install Google Cloud plugin: `steampipe plugin install gcp`
4. Open terminal and run: `steampipe query`
5. To get the status of the VM, run: 

`SELECT name, status` \
`FROM gcp_compute_instance` \
`WHERE name = 'name-of-vm-instance';` 

You should see the below in the terminal (N.B. name is the name of the VM instance):

<img width="589" alt="image" src="https://github.com/user-attachments/assets/66f1f7c5-1e64-4335-b452-2ade48d38a69">
