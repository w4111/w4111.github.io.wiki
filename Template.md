**FOLLOW THIS TEMPLATE BY COPYING IT INTO YOUR OWN PAGE**

Up to five students can be part of a team that contributes to a page.
List the UNI and names of your team members, and what each person contributed in sufficient detail that the staff can identify your contributions.

* ew2493 Eugene Wu
  * wrote the template 
* ab1234 Alagash Brew
  * Wrote the problem, alternatives, and relationship with 4111
* yz9876 Yats Zee
  * clarified second step in tutorial with a code snippet

## Name of the Technology/Tool

### The Problem and Solution

* Explain the problem that it solves.
* How does the technology solve the problem?
* What are the alternatives, and what are the pros and cons of the technology compared with alternatives?  (what makes it unique?)
* How it relates to concpts from 4111.  
* **NOTE: illustrating the relationship with concepts from this class IS BY FAR THE MOST IMPORTANT ASPECT of this extra credit assignment**

Remember, the more detailed and thorough you contrast the technology with the topics in class the better.
We've discussed the relational model, constraints, SQL features, transactions, query execution and optimization, and recovery.   Pick a subset of topics to really dive deep and compare and contrast the similarities and differences between our discussion in class and the technology.

### Tutorial

**Note: Installation is less relevant than a tutorial highlighting the main concepts as they relate to 4111.**

#### Example: Cooking Social APP

In this tutorial, we will build a data pipeline for your cooking social application that processes and optimizes interactions between users (chefs and eaters), surveys, posts, and reviews. This example demonstrates how DocETL can help streamline data extraction, processing, and interaction within your platform by using powerful transformation capabilities to handle complex user inputs and interactions.

##### Step 1: Data Extraction

When chefs complete surveys, they provide details about their meal, such as:

- Meal Title (e.g., "Chinese Banquet")
- Time (e.g., "12/02/2024 19:00")
- State (e.g., "New York")
- City (e.g., "New York City")
- Menu (e.g., "Dumplings, Peking Duck")
- Dietary Restrictions (e.g., "Gluten-Free")
- Meal Types (e.g., "Keto")
- In Return (e.g., "Doing dishes")

Using DocETL, we create an extraction pipeline to gather this survey data. The extraction process includes parsing survey responses and structuring them into usable formats for later processing. DocETL’s data extraction operators will ensure the data is cleaned and normalized for consistent use.

##### Step 2: Data Transformation

Once the survey data is extracted, it must be transformed into a usable format for the app. Here’s how this transformation works:

- Survey to Post Conversion: Each completed survey is transformed into a post. DocETL’s transformation rules can map fields like "meal title," "meal type," and "in return" to appropriate post attributes.

  - For example, "Meal Type" from the survey is mapped to a tag on the post (e.g., "Keto").
  - "Location" (state, city, address) is formatted into a readable address (e.g., "71 Morningside Drive, New York City, New York").
  - "In Return" (e.g., "Doing dishes") is converted into a simple post feature.

- Post Formatting: DocETL’s operators allow for specific formatting of posts, ensuring that large amounts of data (e.g., menu items or dietary restrictions) are neatly organized and presented.

##### Step 3: Data Validation and Optimization

To ensure accuracy and consistency, we use DocETL’s built-in validation tools. Here's how we apply it:

- LLM-powered Optimizer: DocETL helps verify the integrity of survey data. If a chef forgets to input crucial details, like the number of people they will serve, the system can automatically prompt the chef for missing information or make a recommendation.

  Example: If a chef doesn’t input the number of people, the system might suggest, "For a meal of 5 people, we suggest a price range of $10-$20 per person."

This ensures that each post is complete and consistent before it appears on the platform.

##### Step 4: Filtering and Post Interaction

Users can search for posts based on a variety of filters, such as:

- Start/End Time (e.g., 12/02/2024, 19:00)
- State and City (e.g., "New York City")
- Dietary Restrictions (e.g., "Gluten-Free")
- Meal Types (e.g., "Keto")
- In Return (e.g., "Doing dishes")

DocETL processes these filters to optimize search queries and ensure that users can quickly find relevant posts. The system can handle real-time data filtering, ensuring posts match user preferences as soon as they are created or updated.

Example: A user searching for "Keto" meals in "New York City" with "Gluten-Free" dietary restrictions will quickly retrieve matching posts.

##### Step 5: Messaging System Integration

Once users find posts they are interested in, they can initiate conversations with chefs. DocETL can optimize and automate messaging workflows:

- Automated Messaging: When a user clicks on a post, DocETL can automatically generate a message to the chef. For example:

  "Hi, I’d love to try your Keto meal! Can we arrange a time for 7 PM tomorrow at Columbia University?"

This automated messaging system uses DocETL to ensure that messages are formatted and delivered with minimal delay.

#### Tutorial

Write a short tutorial on how to use the technology to solve the example.  It may help to link to a working example (github repo or colab notebook), or a Loom tutorial video.