# Library Loan Management System

A JDBC-based Library Loan Management System developed using Java and Apache Derby database. The project demonstrates database connectivity, CRUD operations, transaction management, and performance benchmarking through a menu-driven console application.

------------------------------------------------------------

Project Overview

The system automates basic library operations such as:
- Adding members
- Adding books
- Processing book loans
- Returning books
- Viewing records
- Performance benchmarking

The project also demonstrates JDBC transaction management using commit and rollback mechanisms to maintain database consistency.

------------------------------------------------------------

Features

- JDBC database connectivity
- CRUD operations
- Transaction management
- Loan processing system
- Menu-driven console interface
- Performance benchmarking
- Batch insert optimization
- Apache Derby embedded database

------------------------------------------------------------

Technologies Used

| Technology     | Purpose                    |
|----------------|----------------------------|
| Java           | Application development    |
| JDBC           | Database connectivity      |
| Apache Derby   | Embedded relational DB     |
| SQL            | Database operations        |
| Eclipse IDE    | Development environment    |

------------------------------------------------------------

Project Structure

src/
└── com/
    └── dbms/
        └── project_2341016436/
            ├── BusinessLogic.java
            ├── ConnectionManager.java
            ├── DatabaseSetup.java
            ├── MainApp.java
            ├── PerformanceEvaluator.java
            └── TransactionService.java

------------------------------------------------------------

Module Description

| Class Name            | Responsibility                 |
|-----------------------|--------------------------------|
| ConnectionManager     | Database connection handling   |
| DatabaseSetup         | Table creation and setup       |
| BusinessLogic         | CRUD operations                |
| TransactionService    | Transaction management         |
| PerformanceEvaluator  | Benchmark evaluation           |
| MainApp               | Menu-driven execution          |

------------------------------------------------------------

Database Tables

Members Table

| Column Name  | Data Type |
|--------------|-----------|
| MemberID     | INT       |
| Name         | VARCHAR   |
| ActiveLoans  | INT       |

Books Table

| Column Name | Data Type |
|-------------|-----------|
| BookID      | INT       |
| Title       | VARCHAR   |
| ISBN        | VARCHAR   |
| Available   | BOOLEAN   |

Loans Table

| Column Name | Data Type |
|-------------|-----------|
| LoanID      | INT       |
| MemberID    | INT       |
| BookID      | INT       |
| LoanDate    | DATE      |
| ReturnDate  | DATE      |

------------------------------------------------------------

JDBC Connection

ConnectionManager.java

```java
private static final String URL =
        "jdbc:derby:libraryDB;create=true";

public static Connection getConnection()
        throws SQLException {

    return DriverManager.getConnection(URL);
}
