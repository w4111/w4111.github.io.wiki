* ab5920 Anushka Bhatnagar
  * wrote the project

## Feldera

### What is Feldera?

Feldera is a specialized streaming query engine which has been developed for handling fast, complex, and dynamic datasets. It allows users to create SQL programs that specify data sources (input tables) and results after computation (views). Its unique feature is the Incremental View Maintenance, which updates the computed outcomes solely based on the modifications in the input (instead of re-computing the entire data again), making it efficient as compared to traditional database systems or streaming engines. This way, Feldera is able to handle millions of records each second and provide query results in milliseconds even after input modifications.

### The Problem and Solution

In this section, I've described a problem scenario and outlined the challenges the corresponding system might face without incorporating Feldera, and how it will become efficient upon utilizing it. This way, we can understand what Feldera is by putting its usability into context.

* **Problem Scenario**

Let's imagine that there is an emergency response agency which has to coordinate aid during natural disasters like hurricanes or wildfires. Their system must do the following:

1. Track incoming reports, such as affected locations and resource needs, from diverse sources such as social media and field reports
2. Analyze and update response plans in real-time as new information is reported.
3. Notify teams of urgent changes, for instance if there's a spike in medical supply requests or blocked evacuation routes
4. Dynamically scale to handle surges in data during peak crises

If the agency incorporates a traditional DBMS, they may face challenges like:

- Low latency as processing millions of data records in real-time is challenging
- High complexity as a lot of customization may be required to integrate data received from various sources (diverse formats)
- Complex resource allocation as determining their priorities could be computationally intensive

* How does the technology solve the problem?
* What are the alternatives, and what are the pros and cons of the technology compared with alternatives?  (what makes it unique?)
* How it relates to concpts from 4111.  
* **NOTE: illustrating the relationship with concepts from this class IS BY FAR THE MOST IMPORTANT ASPECT of this extra credit assignment**

Remember, the more detailed and thorough you contrast the technology with the topics in class the better.
We've discussed the relational model, constraints, SQL features, transactions, query execution and optimization, and recovery.   Pick a subset of topics to really dive deep and compare and contrast the similarities and differences between our discussion in class and the technology.

### Tutorial

**Note: Installation is less relevant than a tutorial highlighting the main concepts as they relate to 4111.**

#### Example

Construct and describe a compelling example for the technology that is motivated by one member's project 1 application. The example and tutorial must be original.

#### Tutorial

Write a short tutorial on how to use the technology to solve the example.  It may help to link to a working example (github repo or colab notebook), or a Loom tutorial video.