Chenhai Mu, CM4391 - All
--

# **Background**

VB.NET (Visual Basic.NET) is a contemporary programming language created by Microsoft. It is built on the .NET framework and allows for the quick construction of various applications. It combines the simplicity and convenience of standard Visual Basic with object-oriented programming (OOP) ideas, enabling developers to design robust and complicated solutions easily. W4111's project utilizes Python with embedded SQL (e.g., SQLite or PostgreSQL) for database interactions. However, VB.NET provides a distinct development method with considerable benefits in some areas:
1). Rapid User Interface Development: Visual Studio's drag-and-drop control design reduces the need to learn extra HTML/CSS and JavaScript.
Integrated Development Environment: Development, debugging, and UI design are all done on the same platform, which reduces tool-switching complexity.
2). Transactional Support and Security: The built-in TransactionScope and parameterized queries provide effective transaction management and SQL injection protection.
3). ADO.NET supports direct connections to popular databases such as SQL Server and MySQL, which reduces setup costs.
These qualities make VB.NET a good option for creating desktop database-driven apps, especially when requiring quick iteration and direct user involvement.

## **NET Development Platform**

The .NET development platform comprises the .NET framework (.NET Framework),. .NET programming technologies, and .NET development tools. The Figure below shows that the.NET framework, including the Common Language Runtime (CLR) and the Base Class Library, is the backbone for the whole development platform. .NETT development technology introduces a new database access mechanism. ADO.NET and Web Application Development Technology ASP.NET, which uses XML technology, has paved the way for a new generation of electronic data exchange standards and enabled network computing. In terms of development tools,.NET supports a variety of languages, including Visual Basic, Visual C++, Visual C#, and Visual J# (also known as VB, C++, C#, and J#), and Visual Studio.NET is a development tool that fully supports.NET.

![image](https://github.com/user-attachments/assets/702e1645-d6a7-41ce-8629-ccb0987536c7)

## **NET Developer Platform Characteristics**

* Support for many programming languages: Programmers may utilize their preferred programming language or a combination of languages while developing an application. Modules created in many languages may be readily merged.
* Multi-application development: Multiple apps may be produced in Visual Studio.NET using any language programming environment, including Windows applications and ASP.NET programs, which are also known as .NET programs.
* Use the same base class library: In conventional language programming environments, various languages have distinct function libraries, and the calling techniques vary. Therefore, the function libraries of multiple languages are incompatible. Modern programming depends significantly on reusable code from libraries, and object-oriented languages make it easier to create class libraries. The .NET framework offers hundreds of reusable classes, and both VB and C++ utilize the same fundamental class library to develop numerous applications.
* Common Language Runtime (CLR): The runtime library offers program execution services and a unified programming language implementation. NET programs must be built twice before they may be executed on the CPU. They are first compiled into a CPU-independent intermediate language (MSIL) program; with the help of the CLR, the intermediate language program is then converted into a program consisting of native CPU instructions to achieve. NET's cross-platform operation.


# **Why Might Choose VB.NET Over Python and Database Tools?**

Python is a popular tool for constructing database-driven applications, particularly when paired with SQLite or PostgreSQL. However, VB.NET thrives in specific contexts owing to its inherent advantages:

Comparative Analysis

![image](https://github.com/user-attachments/assets/588cf73c-049f-41da-8bb8-19cdaad8ed7c)

## Unique Features of VB.NET

1. Visual Studio's drag-and-drop tool simplifies UI construction, eliminating the need for HTML/CSS or frontend framework experience.
   - VB.NET outperforms Python's Tkinter and PyQt regarding development speed and usability.

2. Transaction Management and Database Interaction: - VB.NET's ADO.NET supports native transactions (e.g., 'TransactionScope'), reducing human transaction logic requirements.
   - Python needs explicit database transaction instructions, which raises the danger of missing rollback logic in complicated processes.

3. End-to-End Integration: Visual Studio combines coding, UI design, and debugging into a unified experience.
   - Python programming often requires moving between IDEs (such as PyCharm) and database administration tools (such as pgAdmin), complicating the process.

![image](https://github.com/user-attachments/assets/7e69cf48-83a7-49b9-b602-ed5b5beac220)

---

# Using VB.NET for Database Course Project: 

## The Project Context

As a hypothetical example, imagine we are building a  Library Management System for the W4111 project to demonstrate how VB.NET manages the creation of a database-driven desktop application.

1. Functional Requirements: 
   - Maintain book and user information.
   - Record tracking is used to facilitate book borrowing and return.
   - Create user-friendly interfaces for querying, adding, and updating data.

2. Why VB.NET: 
   - Python's GUI frameworks (e.g., Tkinter) are inefficient for creating intuitive desktop interfaces.
   - The built-in support for VB.NET simplifies transaction-centric operations.
   - Visual Studio's drag-and-drop capabilities considerably reduce the development time.

## Steps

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

## Conclusion: Key Advantages of VB.NET

The preceding sample highlights VB.NET's unique features in:
* Development Efficiency: Quick UI design using drag-and-drop tools.
* Database Interaction: Full SQL and transaction support via ADO.NET.
* Debugging Tools: Visual Studio provides real-time debugging, which improves the development and testing experience. 

We chose VB.NET because of its integrated ecosystem, which allows us to easily construct a feature-rich database application. This makes it an ideal option for desktop applications that need direct database contact.

* Tutorial Resources: https://www.youtube.com/@VBToolbox
* Download for free: https://microsoft-visual-basic.en.softonic.com/download
