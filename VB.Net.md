Chenhai Mu, CM4391 - All
--

Background

VB.NET (Visual Basic.NET) is a contemporary programming language created by Microsoft. It is built on the .NET framework and allows for the quick construction of a wide range of applications. It combines the simplicity and convenience of standard Visual Basic with object-oriented programming (OOP) ideas, enabling developers to easily design robust and complicated solutions. In the 4111 database course project utilize Python with embedded SQL (e.g., SQLite or PostgreSQL) for database interactions. However, VB.NET provides a distinct development method with considerable benefits in some areas:
1). Rapid User Interface Development: Visual Studio's drag-and-drop control design reduces the need to learn extra HTML/CSS and JavaScript.
Integrated Development Environment: Development, debugging, and UI design are all done on the same platform, which reduces tool-switching complexity.
2). Transactional Support and Security: The built-in TransactionScope and parameterized queries provide effective transaction management and SQL injection protection.
3). ADO.NET supports direct connections to popular databases such as SQL Server and MySQL, which reduces setup costs.
These qualities make VB.NET a good option for creating desktop database-driven apps, especially when requiring quick iteration and direct user involvement.

Development of Visual Basic

Basic, established in the 1960s, stands for 'generic symbolic instruction code for beginners.' It consists of a dozen statements, is simple to learn, and allows for man-machine conversation and debugging. It quickly achieved widespread use.
The basic programming language evolved and matured with Microsoft, and the two are closely tied. In the early 1980s, while Microsoft was still developing DOS, it developed Basic, followed by Quick Basic, which had an organized design idea. When Microsoft created the Windows operating system, it improved Basic to Visual Basic, incorporating visual tools into the interface design. It is built on a structured Basic language and has an event-driven operating system. Its birth signals a new era in software design and development. At the same time, Microsoft increased Visual Basic's functionality: VBA (Visual Basic Application) is used in Office as a macro language. In contrast, VBScript and ASP are used for dynamic web page construction.
As Internet technology matured and became more widely used, it eventually became the focal point of the programming sector. To react to this new circumstance, Microsoft suggested the 'anyone, anywhere, at any time, using any device to access services on the Internet' approach in 2000 and introduced the Microsoft.NET development platform. VB.NET was the first programming language offered under this development platform, and it has shown to be an effective tool for designing and implementing database applications.

NET Development Platform

The.NET development platform comprises the.NET framework (.NETT Framework),. .NET programming technologies, and .NET development tools. Figure 7.1.1 shows that the.NET framework, including the Common Language Runtime (CLR) and the Base Class Library, is the backbone for the whole development platform. .NETT development technology introduces a new database access mechanism. ADO.NET and Web Application Development Technology ASP.NET, which uses XML technology, has paved the way for a new generation of electronic data exchange standards and enabled network computing. In terms of development tools,.NET supports a variety of languages, including Visual Basic, Visual C++, Visual C#, and Visual J# (also known as VB, C++, C#, and J#), and Visual Studio.NET is a development tool that fully supports.NET.
![image](https://github.com/user-attachments/assets/702e1645-d6a7-41ce-8629-ccb0987536c7)


Why Might Choose VB.NET Over Python and Database Tools

Python is a popular tool for constructing database-driven applications, particularly when paired with SQLite or PostgreSQL. However, VB.NET thrives in specific contexts owing to its inherent advantages:

Comparative Analysis

![image](https://github.com/user-attachments/assets/588cf73c-049f-41da-8bb8-19cdaad8ed7c)

Unique Features of VB.NET

1. Visual Studio's drag-and-drop tool simplifies UI construction, eliminating the need for HTML/CSS or frontend framework experience.
   - VB.NET outperforms Python's Tkinter and PyQt regarding development speed and usability.

2. Transaction Management and Database Interaction: - VB.NET's ADO.NET supports native transactions (e.g., 'TransactionScope'), reducing human transaction logic requirements.
   - Python needs explicit database transaction instructions, which raises the danger of missing rollback logic in complicated processes.

3. End-to-End Integration: Visual Studio combines coding, UI design, and debugging into a unified experience.
   - Python programming often requires moving between IDEs (such as PyCharm) and database administration tools (such as pgAdmin), complicating the process.

![image](https://github.com/user-attachments/assets/7e69cf48-83a7-49b9-b602-ed5b5beac220)

---

Using VB.NET for Database Course Project: 

The Project Context

As a hypothetical example, imagine we are building a  Library Management System for the W4111 project to demonstrate how VB.NET manages the creation of a database-driven desktop application.

1. Functional Requirements: 
   - Maintain book and user information.
   - Record tracking is used to facilitate book borrowing and return.
   - Create user-friendly interfaces for querying, adding, and updating data.

2. Why VB.NET: 
   - Python's GUI frameworks (e.g., Tkinter) are inefficient for creating intuitive desktop interfaces.
   - The built-in support for VB.NET simplifies transaction-centric operations.
   - Visual Studio's drag-and-drop capabilities considerably reduce the development time.

Steps

1. Database design and implementation

During the database design phase, the library management system's key entities and relationships are established using relational models. This includes:

- Book Table: Contains book information such as title, author, and publishing year.
- User Table: Contains user information like name and email.
- Borrow Record Table: Records book borrowing and return operations, connecting books to users.

Example SQL table structure: 
![image](https://github.com/user-attachments/assets/b09d3cad-bba3-4795-9ca5-2384ae541d41)


---

2. Implementation using VB.NET

UI Design

We rapidly developed the application's interface using Visual Studio's drag-and-drop features.
- DataGridView: Shows query results, such as book details or borrowing data.
- TextBox and Button: Enable user inputs (such as search queries) and trigger functions.

Core Code Examples

1). Loading Book Data:
![image](https://github.com/user-attachments/assets/f7df849a-e1b3-45d4-ac0a-63e2ababf79c)
 

2). Creating a New Book: 
![image](https://github.com/user-attachments/assets/5aad91b4-f05a-4d75-8e01-8aa0ecb48351)


3). Transaction Support for Borrowing Books:
![image](https://github.com/user-attachments/assets/f310cd37-ace1-4c26-b72b-e8c6fe2a43f7)


---

3. Conclusion: Key Advantages of VB.NET

The preceding sample highlights VB.NET's unique features in:
* Development Efficiency: Quick UI design using drag-and-drop tools.
* Database Interaction: Full SQL and transaction support via ADO.NET.
* Debugging Tools: Visual Studio provides real-time debugging, which improves the development and testing experience. 

We chose VB.NET because of its integrated ecosystem, which allows us to easily construct a feature-rich database application. This makes it an ideal option for desktop applications that need direct database contact.

* Tutorial Resources: https://www.youtube.com/@VBToolbox
* Download for free: https://microsoft-visual-basic.en.softonic.com/download
