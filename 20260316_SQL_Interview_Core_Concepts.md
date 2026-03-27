type: Atomic_Note
tags: [sql, databases, interview-prep, queries, joins, transactions]
links: ["[[20260316_Databases_and_NoSQL]]", "[[Index_Interview_Prep]]"]

# SQL Interview Core Concepts (The Cheatsheet)

> Context: What are the most common SQL functions, joins, subqueries, and database objects tested in technical interviews, and how do they mechanically work?

From the perspective of **Donald Chamberlin** (the co-inventor of SQL at IBM), SQL is a declarative language: you tell the database *what* you want, and the query optimizer decides *how* to fetch it. However, passing a SQL interview requires understanding the mechanical order of operations (e.g., `WHERE` filters before `GROUP BY`, `HAVING` filters after `GROUP BY`).

Here is the high-yield index of SQL functions and concepts you absolutely must know for an interview.

---

## 1. Joins (Relational Algebra)
Joins combine columns from two or more tables based on a related column between them.

* **INNER JOIN:** Returns records that have matching values in *both* tables. (The intersection of a Venn diagram).
* **LEFT (OUTER) JOIN:** Returns *all* records from the left table, and the matched records from the right table. (If no match, the right side returns `NULL`).
* **RIGHT (OUTER) JOIN:** Returns *all* records from the right table, and matched records from the left.
* **FULL (OUTER) JOIN:** Returns all records when there is a match in either left or right table. (The union of a Venn diagram).
* **CROSS JOIN:** Returns the Cartesian product of the two tables (every row in Table A combined with every row in Table B). *Warning: $N \times M$ explosive growth.*
* **SELF JOIN:** A regular join, but the table is joined with itself. (Used for hierarchical data, like finding an Employee's Manager in the same `Employees` table).

---

## 2. Aggregate Functions & Grouping
Aggregates perform a calculation on a set of values and return a single value.

* **`COUNT()`:** Returns the number of rows. *Interview Trick:* `COUNT(*)` counts all rows including NULLs; `COUNT(column_name)` ignores NULLs.
* **`SUM()` / `AVG()` / `MAX()` / `MIN()`:** Returns the total, average, highest, or lowest value of a numeric column.
* **`GROUP BY`:** Groups rows that have the same values into summary rows.
* **`HAVING` vs `WHERE`:** 
  - `WHERE` filters rows *before* aggregation happens.
  - `HAVING` filters groups *after* aggregation happens. You cannot use `WHERE SUM(salary) > 50000`, you must use `HAVING SUM(salary) > 50000`.

---

## 3. Subqueries & Nested Queries
A query nested inside another query.

* **Uncorrelated Subquery:** The inner query can run completely independently of the outer query. It runs exactly once.
  * *Example:* `SELECT * FROM Employees WHERE DepartmentID IN (SELECT ID FROM Departments WHERE Name = 'IT')`
* **Correlated Subquery:** The inner query depends on data from the outer query. It runs once *for every single row* evaluated by the outer query. (Terrible for performance).
  * *Example:* `SELECT * FROM Employees e1 WHERE Salary > (SELECT AVG(Salary) FROM Employees e2 WHERE e1.DepartmentID = e2.DepartmentID)`
* **Common Table Expressions (CTEs):** A cleaner way to write subqueries. You define a temporary result set at the top of the query using the `WITH` clause. Highly preferred in modern SQL interviews for readability.

---

## 4. Window Functions (The Advanced Interview Differentiator)
Window functions perform a calculation across a set of table rows that are somehow related to the current row. Unlike aggregate functions, they do *not* collapse the rows into a single output.

* **`ROW_NUMBER()`:** Assigns a unique sequential integer to rows.
* **`RANK()`:** Assigns a rank, but skips numbers for ties (e.g., 1, 2, 2, 4).
* **`DENSE_RANK()`:** Assigns a rank, but does *not* skip numbers for ties (e.g., 1, 2, 2, 3).
* **Syntax Mechanic:** Requires the `OVER(PARTITION BY column1 ORDER BY column2)` clause to define the "window" of rows being evaluated.

---

## 5. Database Objects (Views vs Procedures)

* **VIEW:** A virtual table based on the result set of a saved SQL query. 
  - *Pros:* Simplifies complex queries, provides security by hiding specific columns (e.g., hiding the `Salary` column but showing `Names`). It stores no actual data (unless it is a "Materialized View").
* **STORED PROCEDURE:** A saved batch of SQL statements containing procedural logic (`IF/ELSE`, `WHILE` loops).
  - *Pros:* Reduces network traffic (execute 10 statements with one call), encapsulates business logic securely inside the database engine.

---

## 6. Transactions (ACID Control)
Used to bundle multiple SQL statements into an all-or-nothing execution.

* **`BEGIN TRANSACTION;`**: Starts the block.
* **`COMMIT;`**: Saves all changes made during the transaction permanently to disk.
* **`ROLLBACK;`**: Discards all changes made during the transaction if an error occurred.

---

## 7. Sample Queries to Practice (Homework)

To test your mechanical understanding, try writing the SQL code for these three classic interview prompts. 

**(Assume you have two tables: `Employees(ID, Name, Salary, DepartmentID)` and `Departments(ID, Name)`)**

1. **The Subquery/Aggregation Test:** 
   *Prompt:* Write a query to find the names of all Departments that have exactly 0 employees.
   *(Hint: Use a `LEFT JOIN` and check for NULL, or use `NOT IN` with a subquery).*

2. **The `HAVING` Test:**
   *Prompt:* Write a query to find the names of Departments where the average employee salary is greater than $100,000.
   *(Hint: You must `JOIN` the tables, `GROUP BY` the department name, and filter the result using `HAVING`).*

3. **The Window Function Test (Very Common):**
   *Prompt:* Write a query to find the 2nd highest salary in the entire company.
   *(Hint: There are two ways to do this. The old way uses a `LIMIT 1 OFFSET 1` or a `MAX()` subquery. The modern way uses a CTE with `DENSE_RANK()`).*