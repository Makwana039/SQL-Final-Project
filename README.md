# College Management Database Project

A MySQL database project that demonstrates how to design and manage a
college database using relational tables, constraints, CRUD operations,
joins, subqueries, aggregate functions, string/date functions,
conditional logic, and window functions.

## Project Overview

The database is named `CollegeDB` and stores information about:

-   Departments
-   Students
-   Courses
-   Instructors
-   Student course enrollments

The project also includes practical SQL queries for retrieving and
analysing college data.

## Database Structure

The project contains five tables:

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `Departments`                       Stores department IDs and
                                      department names.

  `Students`                          Stores student details and
                                      enrollment dates.

  `Courses`                           Stores course details, credits, and
                                      the department offering each
                                      course.

  `Instructors`                       Stores instructor details,
                                      department assignments, and
                                      salaries.

  `Enrollments`                       Connects students with the courses
                                      they take.
  -----------------------------------------------------------------------

### Relationships

-   One department can offer many courses.
-   One department can have many instructors.
-   One student can enroll in many courses.
-   One course can have many students.
-   `Enrollments` implements the many-to-many relationship between
    `Students` and `Courses`.

## SQL Concepts Demonstrated

### 1. Database and table creation

-   `CREATE DATABASE`
-   `USE`
-   `CREATE TABLE`
-   `DROP TABLE IF EXISTS`

### 2. Constraints

-   `PRIMARY KEY`
-   `FOREIGN KEY`
-   `NOT NULL`
-   `UNIQUE`
-   `CHECK`

### 3. Data manipulation (CRUD)

-   **Create:** `INSERT`
-   **Read:** `SELECT`
-   **Update:** `UPDATE`
-   **Delete:** `DELETE`

### 4. Filtering and sorting

-   `WHERE`
-   `IN`
-   `ORDER BY`
-   `LIMIT`

### 5. Joins

-   `INNER JOIN`
-   `LEFT JOIN`

### 6. Aggregate functions

-   `COUNT()`
-   `AVG()`
-   `MAX()`
-   `SUM()`

### 7. Grouping

-   `GROUP BY`
-   `HAVING`
-   `COUNT(DISTINCT ...)`

### 8. Subqueries

Nested queries are used to identify students enrolled in courses whose
enrollment count is greater than a specified threshold.

### 9. Date and string functions

-   `YEAR()`
-   `DATE_ADD()`
-   `CURDATE()`
-   `CONCAT()`

### 10. Conditional and window functions

-   `CASE`
-   `SUM() OVER()`
-   Running total with a window frame

## How to Run the Project

1.  Install and open MySQL 8.x or a compatible MySQL environment.
2.  Open MySQL Workbench or your preferred SQL editor.
3.  Copy the SQL script into a new query tab.
4.  Execute the complete script from top to bottom.
5.  Run the individual `SELECT` statements to inspect the results.

The script creates the database if it does not exist, selects it, and
drops the project tables before recreating them. **Running the script
again will delete and recreate these tables, including their existing
data.**

## Notes About the Sample Data

-   The script inserts five initial students, six departments, eight
    courses, and five instructors.
-   It inserts ten enrollment records.
-   The CRUD section adds temporary sample records, updates them, and
    then deletes them.
-   Some analytical queries may return no rows because the sample
    dataset is intentionally small. For example, the query for courses
    with more than five enrolled students and the subquery for courses
    with more than ten students need additional enrollment records to
    produce results.
-   The query for students enrolled in both *Introduction to SQL* and
    *Data Structures* uses `HAVING COUNT(DISTINCT ...) = 2` to require
    enrollment in both courses.
-   The query using `IN` returns students enrolled in either of the two
    named courses.

## Example Analysis Queries

The script includes queries to:

-   Find students who enrolled after a specified date.
-   List courses offered by the Mathematics department.
-   Count students enrolled in each course.
-   Find students taking both *Introduction to SQL* and *Data
    Structures*.
-   Calculate the average course credit.
-   Find the highest instructor salary in the Computer Science
    department.
-   Count distinct enrolled students by department.
-   Retrieve students with their corresponding courses using inner and
    left joins.
-   Extract enrollment years and combine instructor names.
-   Calculate a running total of enrollments across courses.
-   Classify students as `Senior` or `Junior` based on their enrollment
    date.

## Important Design Notes

-   `UNIQUE (Student_ID, Course_ID)` in `Enrollments` prevents the same
    student from being enrolled in the same course more than once.
-   Foreign keys help maintain referential integrity between related
    tables.
-   The `CHECK` constraints validate positive course credits and
    non-negative instructor salaries (where a salary is supplied).
-   The `Student_Status` query uses the current date, so its output can
    change over time.

## Technologies Used

-   **Database:** MySQL
-   **Language:** SQL

## Learning Outcomes

By completing this project, you can practise:

-   Creating a relational database schema.
-   Defining primary and foreign key relationships.
-   Applying constraints to maintain data integrity.
-   Performing CRUD operations.
-   Writing queries with joins, grouping, and subqueries.
-   Using built-in SQL functions.
-   Applying window functions to calculate running totals.

------------------------------------------------------------------------

**Project:** College Management Database\
**Database:** `CollegeDB`\
**File:** SQL project script
