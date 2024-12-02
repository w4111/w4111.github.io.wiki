## Names and UNI
* yx2950 Lorraine Xu
  * What are the alternatives, and what are the pros and cons of the technology compared with alternatives?  (what makes it unique?)
    * Alternative 1
    * Alternative 2
  * Example
* zt2373 Zeyi Tong
  * Explain the problem that it solves.
  * How does the technology solve the problem?
  * How it relates to concpts from 4111.
  * Tutorials

## DocETL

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

### What are the alternatives?

DocETL is a specialized system for LLM-powered data processing pipelines, focusing on handling complex, unstructured datasets like long documents. Below, we compare DocETL with two prominent alternatives and outline its unique advantages.

#### Apache Tika

Apache Tika is an open-source library designed for metadata extraction and text parsing from a broad range of document formats, including PDFs, Word documents, images, and more. Its primary focus is content extraction, making it suitable for lightweight, straightforward workflows. Tika is particularly popular for its compatibility with Java and seamless integration into larger pipelines. However, it lacks advanced document processing features like contextual reasoning or multi-step workflow management. Tika is ideal for projects that need reliable extraction tools without extensive transformation capabilities.

#### AWS Textract

AWS Textract is a cloud-native OCR tool optimized for extracting text, tables, and structured data from scanned or digital documents. It integrates deeply into the AWS ecosystem, enabling users to incorporate extracted data into AWS workflows and applications. Textract is effective for structured document analysis, such as invoices or forms, and supports scalable processing for large document volumes. However, it focuses primarily on structured data extraction and lacks the flexibility needed for unstructured or complex multi-step tasks. This makes Textract suitable for environments where AWS services are already in use and where scalability is key.

### What are the pros and cons of DocETL compared with alternatives?

#### Pros

##### 1. Advanced Document Workflows

###### DocETL

DocETL is uniquely capable of handling advanced workflows, such as map-reduce operations, and supports intricate tasks requiring contextual consistency across documents. Its built-in operators, like “resolve” for entity resolution and “gather” for context preservation during document splitting, enable complex data manipulations that alternatives cannot match. This makes DocETL particularly effective for industries like law and medicine, where precision and multi-step reasoning are critical.

###### Apache Tika and AWS Textract

Neither Apache Tika nor AWS Textract supports advanced document workflows or contextual reasoning. Tika’s primary strength lies in lightweight text extraction, making it unsuitable for managing interdependent document splits or reductions. AWS Textract, while powerful for structured document analysis, lacks features for handling unstructured data and multi-step transformations. These limitations leave both alternatives less effective for use cases requiring high contextual accuracy and workflow complexity.

##### 2. Accuracy and Optimization

###### DocETL

DocETL leverages an LLM-powered optimizer to ensure correctness by experimenting with pipeline rewrites and selecting the most accurate configuration. It can optimize batch sizes, retry tasks that fail validation, and adapt dynamically to workload demands, ensuring consistently high output quality. These features are vital for workflows where errors can have significant consequences, such as medical diagnoses or legal analyses.

###### Apache Tika and AWS Textract

Apache Tika does not include mechanisms for optimizing workflows or validating output, relying entirely on manual adjustments by developers. Similarly, AWS Textract lacks adaptive optimization and retry mechanisms, focusing instead on straightforward data extraction. Both tools may struggle to ensure high accuracy or recover from processing errors in complex workflows, which limits their effectiveness in high-stakes environments.

##### 3. Low-Code Interface

###### DocETL

DocETL’s declarative YAML-based interface provides a low-code solution for designing pipelines while maintaining full control over the logic and LLM prompts. This balance of simplicity and flexibility allows users to define complex workflows without needing extensive programming knowledge. It is particularly useful for teams that want to create and modify pipelines quickly while retaining the ability to fine-tune them as needed.

###### Apache Tika and AWS Textract

Apache Tika requires extensive programming to configure workflows and lacks a low-code interface, making it less accessible for non-developers. AWS Textract, while offering a more user-friendly API, still requires users to write code and lacks DocETL’s fine-grained control over pipeline logic. These factors make both alternatives less efficient for teams that prioritize rapid iteration and minimal coding.

##### 4. Multi-Domain Support

###### DocETL

DocETL is tailored for a wide range of domains, including law, medicine, and social sciences. Its ability to process complex, unstructured datasets and adapt to various domain-specific requirements makes it a versatile solution. It excels in scenarios where domain-specific context, entity resolution, and inter-document relationships are crucial for accurate outputs.

###### Apache Tika and AWS Textract

Apache Tika and AWS Textract are more limited in their domain adaptability. Tika focuses on general-purpose extraction without domain-specific enhancements, while Textract is optimized for structured data and may not perform well with unstructured datasets. These constraints make them less suitable for industries that require nuanced handling of specialized data types.

#### Cons

##### 1. Complexity and Learning Curve

###### DocETL

DocETL’s advanced features, such as LLM-powered optimization and specialized operators, come with a steep learning curve. Although the YAML interface is low-code, the need to understand complex workflows, entity resolution, and optimization logic can be challenging for new users or those with limited technical expertise. This complexity makes onboarding and initial implementation slower compared to simpler tools.

###### Apache Tika and AWS Textract

Apache Tika and AWS Textract are comparatively easier to use for their intended purposes. Tika’s straightforward APIs make it a quick-start tool for developers, while AWS Textract’s documentation and cloud-native services simplify integration into AWS ecosystems. Teams prioritizing ease of use or rapid deployment may find these alternatives more accessible than DocETL.

##### 2. Cost Considerations

###### DocETL

DocETL’s extensive capabilities come at a higher cost compared to its alternatives. The need for computational resources to run LLM-powered pipelines and optimize workflows can significantly increase operational expenses, especially for large-scale projects. For teams or projects with budget constraints, this can make DocETL less feasible despite its advanced capabilities.

###### Apache Tika and AWS Textract

Apache Tika is free and open-source, making it the most cost-effective option for basic extraction tasks. AWS Textract’s pay-as-you-go model provides predictable and scalable pricing, which can be more economical for straightforward workflows. Both alternatives are more budget-friendly for users whose requirements don’t extend to complex document processing.

##### 3. Dependency on LLMs

###### DocETL

DocETL’s reliance on LLM-powered optimization introduces performance variability based on the underlying model and its configuration. Factors such as prompt design, LLM model updates, and API latency can affect processing times and accuracy. This dependency also makes DocETL susceptible to issues like high latency or output errors during transient LLM outages or failures.

###### Apache Tika and AWS Textract

Neither Apache Tika nor AWS Textract relies on LLMs, which makes them more predictable and consistent in terms of performance. Their deterministic algorithms ensure consistent results without the variability introduced by model updates or API interactions, providing reliability in environments where deterministic outputs are essential.

##### 4. Limited Focus on Simple Workflows

###### DocETL

While DocETL excels in complex workflows, it can be overkill for simpler tasks, such as extracting text from PDFs or parsing structured data. The additional setup and optimization steps required to use DocETL effectively may add unnecessary overhead for tasks that could be handled by simpler tools.

###### Apache Tika and AWS Textract

Apache Tika and AWS Textract are better suited for straightforward workflows. Tika’s minimalistic approach is ideal for lightweight tasks, while Textract’s specialization in structured document processing allows users to achieve quick results without the complexity of a broader framework. These tools are more efficient when advanced features of DocETL are not required.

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