# 🗄️ Employee Database – SQL Querying & Analysis


## 📌 Project Overview

This project focuses on **Employee Database Management and SQL Querying** using MySQL. The objective is to explore employee-related information and retrieve meaningful insights by applying different SQL querying techniques.

A relational database named `Employee_db` was created with three interconnected tables: `Employees`, `Departments`, and `Location`.

The dataset contains employee information such as employee ID, name, gender, age, hire date, designation, department, location, and salary.

Using this dataset, I performed various SQL operations, starting from database creation and data insertion to advanced querying techniques, including joins, aggregate functions, and window functions.

This project helped me strengthen my understanding of relational databases and develop hands-on experience in writing SQL queries for data retrieval, manipulation, and analysis.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Understand relational database concepts and table relationships.
- Create databases and tables using SQL commands.
- Insert, retrieve, and update records in a database.
- Apply filtering conditions to extract specific employee information.
- Perform sorting and grouping operations.
- Calculate salary-related metrics using aggregate functions.
- Understand and implement different types of SQL joins.
- Apply window functions to perform ranking and running total calculations.
- Develop problem-solving skills through practical SQL queries.

---

## 🛠️ Tools & Technologies Used

| Tool / Technology | Purpose |
|---|---|
| MySQL | Database management and SQL querying |
| MySQL Workbench 8.0 | Writing and executing SQL queries |
| SQL | Data retrieval, manipulation and analysis |
| GitHub | Project documentation and portfolio presentation |

---

## 📊 Dataset Description

The project uses a sample employee dataset containing employee details across different departments and locations.

### Dataset Summary

| Description | Details |
|---|---:|
| Database Name | Employee_db |
| Total Employees | 30 |
| Total Departments | 13 |
| Total Locations | 4 |
| Total Tables | 3 |
| Salary Data | Available |
| Employee Hiring Dates | Available |

### 🏢 Database Tables

**1. Employees**

This is the main table containing employee-related information.

Columns include:

- Employee_id – Unique employee identification number.
- Employee_name – Name of the employee.
- Gender – Employee gender (M/F).
- Age – Employee age.
- Hire_date – Date of joining.
- Designation – Employee job designation.
- Department_id – Department reference ID.
- Location_id – Location reference ID.
- Salary – Employee salary.

**2. Departments**

This table contains department information.

| Department ID | Department Name |
|---|---|
| 1 | Software Development |
| 2 | Marketing |
| 3 | Data Science |
| 4 | Human Resources |
| 5 | Product Management |
| 6 | Content Creation |
| 7 | Finance |
| 8 | Design |
| 9 | Research and Development |
| 10 | Customer Support |
| 11 | Business Development |
| 12 | IT |
| 13 | Operations |

**3. Location**

This table stores the different employee work locations.

| Location ID | Location Name |
|---|---|
| 1 | Chennai |
| 2 | Bangalore |
| 3 | Hyderabad |
| 4 | Pune |

---

## 🔗 Database Relationships

The database follows a relational structure using Primary Keys and Foreign Keys.

- `Employee_id` is the Primary Key in the Employees table.
- `Department_id` is the Primary Key in the Departments table and a Foreign Key in the Employees table.
- `Location_id` is the Primary Key in the Location table and a Foreign Key in the Employees table.

These relationships help connect employee records with their respective departments and work locations.

---

## 💻 SQL Concepts & Operations Performed

### 1️⃣ Database Creation and Data Insertion

Created the `Employee_db` database and designed the required tables.

SQL concepts covered:

- CREATE DATABASE
- USE
- CREATE TABLE
- PRIMARY KEY
- FOREIGN KEY
- INSERT INTO
- SELECT

**Tasks performed:**
- Created the Employee_db database.
- Created Employees, Departments, and Location tables.
- Defined primary and foreign key constraints.
- Inserted department, location, and employee records.
- Retrieved the inserted records using SELECT statements.

### 2️⃣ SQL Clauses and Operators

Practiced retrieving specific information using different SQL clauses and operators.

**Concepts covered:**
- DISTINCT
- ALIAS (AS)
- WHERE
- AND
- Comparison Operators
- IS NULL
- UPDATE

**Tasks performed:**
- Retrieved unique salary values using DISTINCT.
- Renamed output columns using aliases.
- Filtered employees earning more than ₹50,000 who joined before 2016.
- Identified missing employee designations.
- Updated a NULL designation with the value 'Data Scientist'.

### 3️⃣ Sorting and Grouping Data

Used sorting and grouping techniques to organize employee records and calculate useful statistics.

**Concepts covered:**
- ORDER BY
- ASC and DESC
- LIMIT
- SUM()
- MIN()
- MAX()
- AVG()
- COUNT()
- GROUP BY
- HAVING
- LIKE

**Tasks performed:**
- Sorted employees by department ID in ascending order and salary in descending order.
- Retrieved the first five employees hired in 2018.
- Calculated the total salary of the Finance department.
- Identified the minimum age among employees.
- Found the maximum salary for each location.
- Calculated average salaries for designations containing the word 'Analyst'.
- Identified departments with fewer than three employees.
- Found locations where the average age of female employees was below 30.

### 4️⃣ SQL Joins

Implemented different types of joins to retrieve related information from multiple tables.

**Concepts covered:**

| Join Type | Purpose |
|---|---|
| INNER JOIN | Retrieves matching records from both tables |
| LEFT JOIN | Retrieves all records from the left table and matching records from the right table |
| RIGHT JOIN | Retrieves all records from the right table and matching records from the left table |
| CROSS JOIN | Generates all possible combinations between two tables |
| SELF JOIN | Joins a table with itself |

**Tasks performed:**
- Retrieved employee names, designations, and department names using INNER JOIN.
- Displayed all departments with their respective employee counts using LEFT JOIN.
- Retrieved all locations along with employee names using RIGHT JOIN.
- Generated all possible department and location combinations using CROSS JOIN.
- Identified pairs of employees working in the same department using SELF JOIN.

### 5️⃣ Window Functions

Practiced window functions to perform analytical calculations without collapsing individual employee records into grouped results.

**Concepts covered:**
- RANK()
- DENSE_RANK()
- OVER()
- PARTITION BY
- ORDER BY inside window functions
- SUM() OVER()

**Tasks performed:**

**1. RANK()**

Ranked employees based on their salaries in descending order to identify salary positions.

**2. DENSE_RANK()**

Ranked employees by salary within each department using PARTITION BY, without skipping rank numbers for tied salaries.

**3. Running Total**

Calculated the running total of salaries within each department using SUM() OVER(), PARTITION BY, and ORDER BY.


## 📁 Project Structure

```text
Employee-Database-SQL-Analysis/
│
├── README.md
│
├── MySQL_Querying Data.sql
│
└── MySQL Assignment 2.docx
```

**Files Description:**

- **README.md** – Project overview, database details, SQL concepts, and documentation.
- **MySQL_Querying Data.sql** – Complete SQL script containing database creation, table creation, data insertion, and querying operations.
- **MySQL Assignment 2.docx** – Detailed assignment documentation with SQL queries and MySQL Workbench output screenshots.

---

## 📈 Skills Demonstrated

Through this project, I practiced and strengthened the following technical skills:

- Relational Database Management
- SQL Query Writing
- Data Filtering and Sorting
- Data Manipulation
- Aggregate Functions
- Grouping and Conditional Filtering
- Database Relationships
- Different Types of SQL Joins
- Window Functions
- Ranking and Analytical Calculations
- Data Retrieval and Interpretation

---

## 💡 Key Learnings

Working on this project helped me understand how SQL is used to manage and retrieve information from relational databases.

Some of my key learnings include:

- Building relational databases with multiple interconnected tables.
- Understanding the importance of primary keys and foreign keys.
- Writing SQL queries to retrieve specific information efficiently.
- Handling missing values and updating records.
- Using aggregate functions to summarize employee data.
- Combining multiple tables using different join operations.
- Applying window functions for ranking and cumulative calculations.
- Improving logical thinking and query-writing skills.


## 👩‍💻 About Me

**Hi! I'm Monisha. 👋**

I'm an **Aspiring Data Analyst** interested in transforming raw data into meaningful insights through data analysis and visualization.

I'm continuously developing my technical skills in SQL, Excel, Power BI, and other data analytics tools through hands-on projects and practical learning.

I believe in learning by doing, and this project is one of my steps toward building a strong foundation in data analytics.

### 🌱 Currently Learning
- SQL
- Microsoft Excel
- Power BI
- Data Analytics

### 🎯 Career Goal
To become a skilled Data Analyst and use data-driven insights to support better business decisions.

---

⭐ **If you find this project helpful, please consider giving this repository a star!**

Thank you for visiting my project. Happy Learning! 💙

**– Monisha | Aspiring Data Analyst**
