# PostgreSQL Learning Roadmap & Practice

A beginner-friendly PostgreSQL course and practice workbook for backend developers.

> **Goal:** Learn the PostgreSQL fundamentals needed for real-world backend development and prepare for **Prisma ORM + TypeScript + Node.js/Next.js**.

---

## 📚 Table of Contents

- [1. Prerequisites](#1-prerequisites)
- [2. Learning Path](#2-learning-path)
- [3. Setup](#3-setup)
- [4. Module 01 — Database Fundamentals](#4-module-01--database-fundamentals)
- [5. Module 02 — Tables and Data Types](#5-module-02--tables-and-data-types)
- [6. Module 03 — INSERT](#6-module-03--insert)
- [7. Module 04 — SELECT](#7-module-04--select)
- [8. Module 05 — Filtering](#8-module-05--filtering)
- [9. Module 06 — Sorting and Pagination](#9-module-06--sorting-and-pagination)
- [10. Module 07 — UPDATE and DELETE](#10-module-07--update-and-delete)
- [11. Module 08 — Constraints](#11-module-08--constraints)
- [12. Module 09 — Aggregate Functions](#12-module-09--aggregate-functions)
- [13. Module 10 — GROUP BY and HAVING](#13-module-10--group-by-and-having)
- [14. Module 11 — Relationships](#14-module-11--relationships)
- [15. Module 12 — JOIN](#15-module-12--join)
- [16. Module 13 — Subqueries](#16-module-13--subqueries)
- [17. Module 14 — Functions and Dates](#17-module-14--functions-and-dates)
- [18. Module 15 — Transactions](#18-module-15--transactions)
- [19. Module 16 — Indexes](#19-module-16--indexes)
- [20. Module 17 — Database Design](#20-module-17--database-design)
- [21. Module 18 — PostgreSQL Features](#21-module-18--postgresql-features)
- [22. Module 19 — PostgreSQL + Node.js](#22-module-19--postgresql--nodejs)
- [23. Module 20 — Prisma Preparation](#23-module-20--prisma-preparation)
- [24. Practice Projects](#24-practice-projects)
- [25. Final Practice Sheet](#25-final-practice-sheet)
- [26. Interview Checklist](#26-interview-checklist)
- [27. Quick Reference](#27-quick-reference)

---

# 1. Prerequisites

You should have basic knowledge of:

- JavaScript / TypeScript basics
- Node.js basics
- Basic programming concepts
- Basic idea of databases
- Basic terminal usage

You **do not** need to be an SQL expert before starting.

---

# 2. Learning Path

```text
PostgreSQL Installation
        ↓
Database Fundamentals
        ↓
Tables & Data Types
        ↓
INSERT
        ↓
SELECT
        ↓
WHERE / Filtering
        ↓
ORDER BY / LIMIT
        ↓
UPDATE / DELETE
        ↓
Constraints
        ↓
Aggregate Functions
        ↓
GROUP BY / HAVING
        ↓
Relationships
        ↓
JOIN
        ↓
Subqueries
        ↓
Transactions
        ↓
Indexes
        ↓
Database Design
        ↓
PostgreSQL + Node.js
        ↓
Prisma ORM
        ↓
Prisma + TypeScript + Next.js
```

---

# 3. Setup

## 3.1 Install PostgreSQL

Recommended tools:

- PostgreSQL Server
- pgAdmin 4
- `psql` command-line tool

Default PostgreSQL port:

```text
5432
```

## 3.2 Verify Installation

In a terminal:

```bash
psql --version
```

Expected output will contain your PostgreSQL version.

## 3.3 Create Your Learning Database

```sql
CREATE DATABASE postgres_learning;
```

Connect to it in pgAdmin or `psql`.

---

# 4. Module 01 — Database Fundamentals

## Learn

Understand:

- Database
- DBMS
- RDBMS
- PostgreSQL
- Database
- Schema
- Table
- Row
- Column
- Record
- Primary key
- Foreign key

## Example

```text
Database
└── Schema
    └── Table
        ├── Column
        ├── Column
        └── Row
```

Example table:

| id | name | department | cgpa |
|---:|---|---|---:|
| 101 | MD Alex | CSE | 3.89 |
| 102 | MD Bob | EEE | 3.80 |

## Exercise 01

Answer in your own words:

1. What is PostgreSQL?
2. What is a database?
3. What is a table?
4. What is a row?
5. What is a column?
6. What is a schema?
7. What is the difference between SQL and PostgreSQL?

---

# 5. Module 02 — Tables and Data Types

## Learn

Common PostgreSQL data types:

```text
INTEGER / INT
BIGINT
VARCHAR
TEXT
BOOLEAN
NUMERIC
DECIMAL
REAL
DOUBLE PRECISION
DATE
TIMESTAMP
UUID
JSONB
ARRAY
```

## Example

```sql
CREATE TABLE student_data (
    id INT,
    name VARCHAR(50),
    dept VARCHAR(20),
    cgpa NUMERIC(3,2)
);
```

## Exercise 02

Create a table named `employees` with:

```text
id
name
email
department
salary
joining_date
is_active
```

Choose suitable PostgreSQL data types.

## Exercise 03

Create:

```text
products
```

with:

```text
id
name
price
stock
description
created_at
```

---

# 6. Module 03 — INSERT

## Learn

### Insert one row

```sql
INSERT INTO student_data (id, name, dept, cgpa)
VALUES (101, 'MD Alex', 'CSE', 3.89);
```

### Insert multiple rows

```sql
INSERT INTO student_data (id, name, dept, cgpa)
VALUES
(101, 'MD Alex', 'CSE', 3.89),
(102, 'MD Bob', 'EEE', 3.80),
(103, 'MD Carry', 'CSE', 3.70);
```

> **Important:** SQL string values use single quotes: `'CSE'`.

## Exercises

1. Insert 10 students.
2. Insert 5 products.
3. Insert 5 employees.
4. Insert at least two students from each of three departments.

---

# 7. Module 04 — SELECT

## Learn

```sql
SELECT * FROM student_data;
```

Select specific columns:

```sql
SELECT name, dept
FROM student_data;
```

Use aliases:

```sql
SELECT name AS student_name
FROM student_data;
```

## Exercises

Using `student_data`:

1. Show all students.
2. Show only `name`.
3. Show `name` and `cgpa`.
4. Show `name`, `dept`, and `cgpa`.
5. Rename `cgpa` as `GPA`.

---

# 8. Module 05 — Filtering

## WHERE

```sql
SELECT *
FROM student_data
WHERE dept = 'CSE';
```

## Comparison operators

```text
=
<>
>
<
>=
<=
```

## AND / OR / NOT

```sql
SELECT *
FROM student_data
WHERE dept = 'CSE'
AND cgpa > 3.70;
```

## IN

```sql
SELECT *
FROM student_data
WHERE dept IN ('CSE', 'EEE');
```

## BETWEEN

```sql
SELECT *
FROM student_data
WHERE cgpa BETWEEN 3.50 AND 4.00;
```

## LIKE

```sql
SELECT *
FROM student_data
WHERE name LIKE 'MD%';
```

## ILIKE

```sql
SELECT *
FROM student_data
WHERE name ILIKE '%alex%';
```

## NULL

Learn:

```sql
IS NULL
IS NOT NULL
```

## Exercises

1. Find all CSE students.
2. Find students with CGPA greater than 3.75.
3. Find students with CGPA between 3.50 and 3.90.
4. Find CSE or EEE students.
5. Find students whose name starts with `MD`.
6. Find students whose name contains `alex` case-insensitively.
7. Find rows where a selected column is NULL.

---

# 9. Module 06 — Sorting and Pagination

## ORDER BY

```sql
SELECT *
FROM student_data
ORDER BY cgpa DESC;
```

## LIMIT

```sql
SELECT *
FROM student_data
LIMIT 5;
```

## OFFSET

```sql
SELECT *
FROM student_data
LIMIT 5 OFFSET 5;
```

## DISTINCT

```sql
SELECT DISTINCT dept
FROM student_data;
```

## Exercises

1. Show highest CGPA first.
2. Show lowest CGPA first.
3. Sort students by name.
4. Find the top 3 students.
5. Find students 4–6.
6. Show unique departments.

---

# 10. Module 07 — UPDATE and DELETE

## UPDATE

```sql
UPDATE student_data
SET cgpa = 3.95
WHERE id = 101;
```

## Multiple columns

```sql
UPDATE student_data
SET name = 'MD Alex',
    dept = 'CSE'
WHERE id = 101;
```

## DELETE

```sql
DELETE FROM student_data
WHERE id = 103;
```

## TRUNCATE

```sql
TRUNCATE TABLE student_data;
```

## DROP

```sql
DROP TABLE student_data;
```

Understand the difference between:

```text
DELETE
TRUNCATE
DROP
```

## Exercises

1. Update one student's CGPA.
2. Update a student's department.
3. Update multiple columns.
4. Delete one student.
5. Delete all students from one department.
6. Explain DELETE vs TRUNCATE vs DROP.

> **Safety habit:** Before UPDATE/DELETE, run the same `WHERE` condition with `SELECT`.

---

# 11. Module 08 — Constraints

Constraints protect your data.

## PRIMARY KEY

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

## NOT NULL

```sql
name VARCHAR(100) NOT NULL
```

## UNIQUE

```sql
email VARCHAR(150) UNIQUE
```

## DEFAULT

```sql
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```

## CHECK

```sql
cgpa NUMERIC(3,2)
CHECK (cgpa >= 0 AND cgpa <= 4)
```

## Example

```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    department VARCHAR(50) NOT NULL,
    cgpa NUMERIC(3,2) CHECK (cgpa >= 0 AND cgpa <= 4),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Exercises

Create a `users` table with:

- Primary key
- Required name
- Unique email
- Default role
- Default created time
- Age validation

Then try inserting invalid data and observe the errors.

---

# 12. Module 09 — Aggregate Functions

## COUNT

```sql
SELECT COUNT(*)
FROM students;
```

## AVG

```sql
SELECT AVG(cgpa)
FROM students;
```

## MAX

```sql
SELECT MAX(cgpa)
FROM students;
```

## MIN

```sql
SELECT MIN(cgpa)
FROM students;
```

## SUM

```sql
SELECT SUM(salary)
FROM employees;
```

## Exercises

1. Count students.
2. Find average CGPA.
3. Find highest CGPA.
4. Find lowest CGPA.
5. Find total employee salary.
6. Count students in CSE.

---

# 13. Module 10 — GROUP BY and HAVING

## GROUP BY

```sql
SELECT dept, COUNT(*)
FROM students
GROUP BY dept;
```

## Average per department

```sql
SELECT dept, AVG(cgpa)
FROM students
GROUP BY dept;
```

## HAVING

```sql
SELECT dept, AVG(cgpa)
FROM students
GROUP BY dept
HAVING AVG(cgpa) > 3.50;
```

Remember:

```text
WHERE  → filters rows
HAVING → filters groups
```

## Exercises

1. Count students per department.
2. Find average CGPA per department.
3. Find highest CGPA per department.
4. Find departments with more than 2 students.
5. Find departments whose average CGPA is greater than 3.50.

---

# 14. Module 11 — Relationships

Learn:

```text
One-to-One
One-to-Many
Many-to-Many
```

## One-to-One

```text
User ───── Profile
  1          1
```

## One-to-Many

```text
Teacher ───── Courses
   1             many
```

## Many-to-Many

```text
Students ←── Enrollments ──→ Courses
```

## Foreign Key

```sql
CREATE TABLE enrollments (
    id INT PRIMARY KEY,
    student_id INT REFERENCES students(id),
    course_id INT REFERENCES courses(id)
);
```

## Exercises

Create:

```text
students
courses
enrollments
```

Requirements:

- Student has many enrollments.
- Course has many enrollments.
- Enrollment belongs to one student.
- Enrollment belongs to one course.

---

# 15. Module 12 — JOIN

## INNER JOIN

```sql
SELECT
    students.name,
    courses.course_name
FROM students
INNER JOIN enrollments
    ON students.id = enrollments.student_id
INNER JOIN courses
    ON courses.id = enrollments.course_id;
```

## LEFT JOIN

```sql
SELECT
    students.name,
    enrollments.course_id
FROM students
LEFT JOIN enrollments
    ON students.id = enrollments.student_id;
```

Understand:

```text
INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL OUTER JOIN
CROSS JOIN
SELF JOIN
```

Focus most on:

```text
INNER JOIN
LEFT JOIN
```

## Exercises

Using `students`, `courses`, and `enrollments`:

1. Show student + course.
2. Show all students, including students with no enrollment.
3. Show all courses, including courses with no students.
4. Find the courses taken by a particular student.
5. Count students per course.
6. Find students enrolled in more than one course.

---

# 16. Module 13 — Subqueries

## Example

Find students above average:

```sql
SELECT *
FROM students
WHERE cgpa > (
    SELECT AVG(cgpa)
    FROM students
);
```

## Exercises

1. Find students above average CGPA.
2. Find the student with the maximum CGPA.
3. Find departments whose average CGPA is above the overall average.
4. Find employees earning more than average salary.

---

# 17. Module 14 — Functions and Dates

## String functions

Learn:

```sql
LOWER()
UPPER()
LENGTH()
CONCAT()
TRIM()
```

Example:

```sql
SELECT UPPER(name)
FROM students;
```

## Date/time

Learn:

```sql
CURRENT_DATE
CURRENT_TIMESTAMP
NOW()
```

Example:

```sql
SELECT NOW();
```

## Exercises

1. Convert names to uppercase.
2. Find name length.
3. Combine first and last name.
4. Find users created today.
5. Sort users by creation time.

---

# 18. Module 15 — Transactions

Transactions are important when multiple database operations must succeed together.

## Example

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

Cancel:

```sql
ROLLBACK;
```

Learn:

```text
Atomicity
Consistency
Isolation
Durability
```

## Exercise

Create an `accounts` table.

Simulate transferring money between two accounts.

Practice:

1. Successful transaction → COMMIT.
2. Failed transaction → ROLLBACK.
3. Explain why transactions are important.

---

# 19. Module 16 — Indexes

## Create index

```sql
CREATE INDEX idx_students_email
ON students(email);
```

Learn:

- What is an index?
- Why indexes improve reads
- Index trade-offs
- Primary key indexes
- Unique indexes
- When not to create unnecessary indexes

## Exercise

Create a large enough sample table and create indexes on:

```text
email
department
created_at
```

Understand which columns are good candidates for indexing.

---

# 20. Module 17 — Database Design

Learn:

- Entity
- Attribute
- Relationship
- ER diagram
- Primary key
- Foreign key
- Normalization
- 1NF
- 2NF
- 3NF
- Referential integrity

## Exercise

Design an e-commerce database:

```text
users
products
categories
orders
order_items
payments
```

Draw the relationships before writing SQL.

---

# 21. Module 18 — PostgreSQL Features

Learn the basics of:

## UUID

```sql
id UUID
```

## ENUM

```sql
CREATE TYPE user_role AS ENUM ('USER', 'ADMIN');
```

## JSONB

```sql
metadata JSONB
```

## ARRAY

```sql
tags TEXT[]
```

## Exercise

Create a `products` table containing:

- UUID id
- name
- price
- tags array
- JSONB metadata
- created timestamp

Don't worry about advanced PostgreSQL internals yet.

---

# 22. Module 19 — PostgreSQL + Node.js

After learning SQL, connect PostgreSQL with your backend.

Recommended stack:

```text
Node.js
Express.js
TypeScript
PostgreSQL
```

Build:

```text
POST   /students
GET    /students
GET    /students/:id
PATCH  /students/:id
DELETE /students/:id
```

## API Exercise

Build a Student Management API.

Requirements:

- Create student
- Get all students
- Get one student
- Update student
- Delete student
- Search by department
- Sort by CGPA
- Pagination

---

# 23. Module 20 — Prisma Preparation

Now you're ready to start Prisma.

Before Prisma, make sure you understand:

```text
✅ Tables
✅ Columns
✅ Data types
✅ CRUD
✅ Primary keys
✅ Foreign keys
✅ Constraints
✅ One-to-One
✅ One-to-Many
✅ Many-to-Many
✅ JOIN
✅ GROUP BY
✅ Transactions
✅ Index basics
```

Then learn:

```text
Prisma
├── Installation
├── Prisma Schema
├── Models
├── Prisma Client
├── Migrations
├── CRUD
├── Relations
├── Filtering
├── Sorting
├── Pagination
├── Transactions
└── Prisma + TypeScript
```

---

# 24. Practice Projects

## 🟢 Project 01 — Student Management System

Tables:

```text
students
departments
courses
enrollments
```

Features:

- Add student
- Update student
- Delete student
- Search student
- Department filter
- Course enrollment
- CGPA statistics

---

## 🟡 Project 02 — Library Management System

Tables:

```text
users
books
authors
categories
borrowings
```

Features:

- Add books
- Register users
- Borrow book
- Return book
- Find overdue books
- Find most borrowed books
- Search books

---

## 🟠 Project 03 — E-commerce Database

Tables:

```text
users
categories
products
orders
order_items
payments
```

Features:

- Product management
- User management
- Order creation
- Multiple products per order
- Payment records
- Order history
- Product search
- Sales reports

---

## 🔴 Project 04 — Course Platform

Recommended because it is close to a real-world application.

Tables:

```text
users
courses
categories
lessons
enrollments
reviews
payments
```

Relationships:

```text
User
 ├── Courses
 ├── Enrollments
 ├── Reviews
 └── Payments

Course
 ├── Lessons
 ├── Enrollments
 └── Reviews
```

---

# 25. Final Practice Sheet

Try these **without looking at solutions**.

## Part A — Basic

### Q1
Create a `students` table with:

```text
id
name
email
department
cgpa
created_at
```

Use appropriate constraints.

### Q2

Insert 10 students.

### Q3

Show all students.

### Q4

Show only CSE students.

### Q5

Show students with CGPA > 3.75.

### Q6

Sort students by CGPA descending.

### Q7

Show the top 3 students.

---

## Part B — Intermediate

### Q8

Find the average CGPA.

### Q9

Find the highest CGPA.

### Q10

Count students per department.

### Q11

Find departments with more than 3 students.

### Q12

Update a student's CGPA.

### Q13

Delete a student.

### Q14

Find unique departments.

### Q15

Find students whose names contain `a`.

---

## Part C — Relationships

Create:

```text
students
courses
enrollments
```

### Q16

Add foreign keys.

### Q17

Insert sample data.

### Q18

Show student + course names using JOIN.

### Q19

Find students with no courses.

### Q20

Find courses with no students.

### Q21

Count students per course.

### Q22

Find students taking more than one course.

---

## Part D — Advanced Beginner

### Q23

Find students above average CGPA.

### Q24

Find the highest CGPA in each department.

### Q25

Create an index on email.

### Q26

Create a transaction for two account transfers.

### Q27

Explain when to use `COMMIT` and `ROLLBACK`.

---

# 26. Interview Checklist

Before saying:

> "I know PostgreSQL"

you should be able to explain:

### Fundamentals

- What is PostgreSQL?
- PostgreSQL vs MySQL?
- SQL vs PostgreSQL?
- What is a schema?
- What is a table?

### Keys & Constraints

- Primary key?
- Foreign key?
- Unique?
- NOT NULL?
- CHECK?
- DEFAULT?

### Queries

- SELECT?
- WHERE?
- ORDER BY?
- GROUP BY?
- HAVING?
- LIMIT?
- OFFSET?
- DISTINCT?

### Relationships

- One-to-one?
- One-to-many?
- Many-to-many?
- Junction table?

### JOIN

- INNER JOIN?
- LEFT JOIN?
- RIGHT JOIN?
- FULL JOIN?

### Performance

- What is an index?
- Why use indexes?
- What are the trade-offs?

### Transactions

- What is a transaction?
- COMMIT?
- ROLLBACK?
- ACID?

### Prisma

- Why use Prisma?
- Prisma vs PostgreSQL?
- What is an ORM?
- What is Prisma Client?
- What is Prisma Migration?
- How do Prisma relations work?

---

# 27. Quick Reference

## Database

```sql
CREATE DATABASE database_name;
```

## Table

```sql
CREATE TABLE table_name (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

## Insert

```sql
INSERT INTO table_name (id, name)
VALUES (1, 'Alex');
```

## Select

```sql
SELECT * FROM table_name;
```

## Filter

```sql
SELECT *
FROM table_name
WHERE id = 1;
```

## Update

```sql
UPDATE table_name
SET name = 'Bob'
WHERE id = 1;
```

## Delete

```sql
DELETE FROM table_name
WHERE id = 1;
```

## Sort

```sql
SELECT *
FROM table_name
ORDER BY name ASC;
```

## Limit

```sql
SELECT *
FROM table_name
LIMIT 10;
```

## Count

```sql
SELECT COUNT(*)
FROM table_name;
```

## Group

```sql
SELECT department, COUNT(*)
FROM students
GROUP BY department;
```

## Join

```sql
SELECT *
FROM students
JOIN enrollments
ON students.id = enrollments.student_id;
```

## Transaction

```sql
BEGIN;

-- queries

COMMIT;
```

Cancel:

```sql
ROLLBACK;
```

---

# 🎯 Completion Checklist

Track your progress:

- [ ] PostgreSQL installed
- [ ] pgAdmin understood
- [ ] Database creation
- [ ] Tables
- [ ] Data types
- [ ] INSERT
- [ ] SELECT
- [ ] WHERE
- [ ] ORDER BY
- [ ] LIMIT / OFFSET
- [ ] UPDATE
- [ ] DELETE
- [ ] Constraints
- [ ] Aggregate functions
- [ ] GROUP BY
- [ ] HAVING
- [ ] Foreign keys
- [ ] Relationships
- [ ] INNER JOIN
- [ ] LEFT JOIN
- [ ] Subqueries
- [ ] Transactions
- [ ] Indexes
- [ ] Normalization
- [ ] UUID
- [ ] ENUM
- [ ] JSONB
- [ ] PostgreSQL + Node.js
- [ ] Student project
- [ ] E-commerce project
- [ ] Ready for Prisma

---

## 🚀 Final Goal

```text
PostgreSQL
    ↓
SQL
    ↓
Database Design
    ↓
Node.js + PostgreSQL
    ↓
Prisma ORM
    ↓
Prisma + TypeScript
    ↓
Express / Next.js
    ↓
Production Backend
```

**Recommended study rule:** Don't just read the examples. For every module, create the table, insert your own data, write the queries yourself, intentionally make a few mistakes, and fix them. That will make the concepts much stronger.

