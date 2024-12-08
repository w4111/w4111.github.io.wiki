* er2788 Emanuela Romanó - project owner

## Steampipe

### The Problem and Solution

**1 - WHAT PROBLEM DOES STEAMPIPE SOLVE?**

  Steampipe streamlines the retrieval and analysis of data across cloud services and APIs. Traditionally, the process of obtaining information from various cloud platforms, SaaS applications, and other services would require access to multiple APIs, each with its own documentation and data formats.
 
 The problems it solves include:
 - **Data Fragmentation Across Platforms:**
Resources are spread across multiple platforms, each with its own APIs, CLIs, or dashboards, making it more difficult and time consuming to retrieve data​. Indeed, traditionally, the process of obtaining information from various cloud platforms, SaaS applications, and other services would require access to multiple APIs, each with its own documentation and data formats.

 - **Inefficiency in Data Access:**
Retrieving resource information involves developing REST API calls, deciphering responses, or managing different CLIs, which can require different syntaxes if the data is sourced from different platforms​.
 - **Limited Unified Insights:**
Existing tools are often limited to specific ecosystems. For example, Clusterpedia only provides solutions for Kubernetes.




**2 - HOW DOES STEAMPIPE SOLVE THE PROBLEM?**

 Steampipe solves these issues by:
 - **SQL-based Querying:**
Provides a SQL interface to query resources across multiple platforms, enabling a consistent and efficient way to fetch data​​. It allows developers to access the necessary data, as long as they know SQL.
 - **Wide Scope Through Plugins:**
Steampipe has over 140 plugins. Therefore, it allow integration with many platforms, from cloud services (e.g. GCP, AWS) to SaaS tools like GitHub and Slack​​. Data sources that Steampipe can query include:  
    - Cloud providers like AWS, Azure, Oracle Cloud  
    - Structured files like CSV, YML, and Terraform  
    - Network services like DNS and HTTP  
    - Cloud-based services like GitHub, Salesforce, and ServiceNow
 - **Relational Representation of Resources:**
Resources are represented as tables in a PostgreSQL or SQLite database, making them easy to query, join, and aggregate​​.
 - **Flexibility of Data Outputs:**
Outputs are available in many formats (e.g., JSON, CSV, relational views), which enables compatibility with different automation tools and Business Intelligence  dashboards​​.
 - **Caching and Performance Enhancements:**
With Steampipe, retrieved data are stored in ephemeral tables. This reduces repetitive API calls, and improves response times​. 
 - **Cross-Platform Data Aggregation:**
Since the data from different sources are stored in a relational representation, they can be combined and aggregated in the same way as it is done for standard SQL tables. 

  
**3 - WHAT ARE ALTERNATIVES, AND WHAT ARE THE PROS AND CONS OF STEAMPIPE VS ALTERNATIVES?**

  Alternative technologies include:
 - **Clusterpedia**:
Designed specifically for managing Kubernetes clusters.
 - **Platform-Specific Tools**:
AWS CLI, Azure CLI, Google Cloud SDK.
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
      <td>Steampipe is multi-platform</td>
      <td>Limited to Kubernetes</td>
      <td>Customizable, but it is still platform-specific</td>
      <td>Limited to one platform</td>
    </tr>
    <tr>
      <td><strong>Ease of Use</strong></td>
      <td>SQL-based, easy for most users</td>
      <td>Relies on Kubernetes API, specific for K8s users</td>
      <td>Requires programming skills</td>
      <td>Requires access to CLI/UI and has limited SQL support</td>
    </tr>
    <tr>
      <td><strong>Performance</strong></td>
      <td>Slower for large setups and not optimized for real-time data pulling</td>
      <td>Faster due to proactive data collection: it stores different cluster data in a central repository ahead of time</td>
      <td>Dependent on implementation</td>
      <td>High for specific use cases, but not very scalable</td>
    </tr>
    <tr>
      <td><strong>Insight of Historical Data</strong></td>
      <td>Limited, mainly focused on current state</td>
      <td>Good for Kubernetes events</td>
      <td>Requires a manual setup</td>
      <td>Rarely supports historical data</td>
    </tr>
    <tr>
      <td><strong>Extensibility</strong></td>
      <td>Custom plugins available</td>
      <td>Limited</td>
      <td>Fully flexible but requires specific coding for different platforms (high effort)</td>
      <td>Limited to the specific platform</td>
    </tr>
  </tbody>
</table>


<br>


**4 - HOW DOES IT RELATE TO THE CONCEPT OF SQL FEATURES FROM 4111?**

We look at how Steampipe relates to SQL Features and focus on 6 different aspects:
- Functionality
- Data Interaction
- Performance
- Extensibility
- Historical and Real-Time Data
- Use Cases

<table>
    <thead><tr></tr></thead>
    <tr>
        <th colspan="3"">FUNCTIONALITY</th>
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
        <td>Query Language used to interact with relational databases.</td>
        <td>Provides an interface to query different platforms (e.g. Cloud, SaaS) via SQL.</td>
    </tr>
    <tr>
        <th>Data Source</th>
        <td>Queries data from relational database tables.</td>
        <td>Queries live data from APIs of various platforms, and treats them  as SQL tables.</td>
    </tr>
    <tr>
        <th>Data Type Management</th>
        <td>Retrieves relational data.</td>
        <td>Converts API responses into relational formats, such as PostgreSQL tables.</td>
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
            <td>Pulls data on-demand from APIs, and chaches results for efficiency purposes.</td>
        </tr>
        <tr>
            <td><strong>Query Syntax</strong></td>
            <td>Standard SQL syntax.</td>
            <td>Extends SQL to allow querying schemas derived from API calls .</td>
        </tr>
        <tr>
            <td><strong>Schema Definition</strong></td>
            <td>Pre-defined schema with fixed columns and data types.</td>
            <td>Dynamically defines schemas based on API responses. It relies on JSONB for nested data.</td>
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
            <td>Optimized for high-speed data retrieval from (indexed) tables.</td>
            <td>Speed depends on the response time of API calls; performance is improved through caching but it may lead to stale data.</td>
        </tr>
        <tr>
            <td><strong>Data Volume</strong></td>
            <td>Efficiently handles large datasets via indexing and query optimization.</td>
            <td>Limited by API and real-time retrieval constraints. It is not designed for datasets with high-throughput.</td>
        </tr>
        <tr>
            <td><strong>Scalability</strong></td>
            <td>Scales well with large databases and distributed database systems.</td>
            <td>Performance can decrease significantly with large-scale, multi-platform queries.</td>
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
      <td>Supports complex query construction.</td>
      <td>Supports SQL features, but JSONB fields complicate querying deeply nested API responses.</td>
    </tr>
    <tr>
      <td><strong>Plugin/Integration</strong></td>
      <td>Relies on database extensions to add custom functionalities.</td>
      <td>Relies on plugins to connect to new platforms or add new data sources.</td>
    </tr>
    <tr>
      <td><strong>Data Transformation</strong></td>
      <td>Transformation via SQL functions (e.g., CAST)</td>
      <td>Includes SQL transformations, but handling JSON data can make transformations more difficult.</td>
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
      <td>Maintains historical data through transactional logging.</td>
      <td>Does not support history by default. It requires external caching or snapshots.</td>
    </tr>
    <tr>
      <td><strong>Real-Time Queries</strong></td>
      <td>Not inherently real-time unless paired with streaming technologies, such as Kafka.</td>
      <td>Retrieves real-time data directly from APIs on-demand. However, due to caching, it can output obsolete information if the same API is called repeatedly.</td>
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
      <td>Data retrieval, analysis, and manipulation in a structured database.</td>
      <td>Monitoring, reporting, and aggregating metadata across different platforms.</td>
    </tr>
    <tr>
      <td><strong>Automation</strong></td>
      <td>Frequently integrated into ETL pipelines or dashboards.</td>
      <td>Ideal for on-demand reporting and auditing, but it is less suited for large-scale ETL workflows.</td>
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

For project 1, my teammate and I built an application, which allows patients to book appointments with doctors, and which stores medical information of patients. The flask application frontend was deployed in GCP. 

A possible use for Steampipe would be to check if the GCP instance is running, to ensure that the application can be accessed. 

#### Tutorial

**Prerequisites**: gcloud set up on local machine and connected to the GCP instance.

In the terminal:
1. Install Steampipe: `brew install turbot/tap/steampipe`
2. Install Google Cloud plugin: `steampipe plugin install gcp`
3. Start the query interface: `steampipe query`
3. To get the status of the VM, run: 

`SELECT name, status` \
`FROM gcp_compute_instance` \
`WHERE name = 'name-of-vm-instance';` 

You should see the below in the terminal, where "name-of-vm-instance" is the name of the VM instance that is being queried:

<img width="589" alt="image" src="https://github.com/user-attachments/assets/66f1f7c5-1e64-4335-b452-2ade48d38a69">
