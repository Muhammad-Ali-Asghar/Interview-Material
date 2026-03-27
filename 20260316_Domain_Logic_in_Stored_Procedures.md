type: Atomic_Note
tags: [databases, sql, stored-procedures, domain-driven-design, architecture]
links: ["[[20260316_Design_Patterns_and_Code_Design]]", "[[20260316_Updating_Stored_Procedures]]", "[[Index_Database_Refactoring]]"]

# Domain Logic in Stored Procedures (Pros & Cons)

> Context: What are the architectural trade-offs of holding business/domain logic in database stored procedures instead of in the application layer (e.g., Java, Node, Python)?

From the perspective of **Martin Fowler** (who coined the term *Anemic Domain Model*) and modern advocates of Domain-Driven Design (DDD), pushing business logic into the database via Stored Procedures was the default enterprise architecture of the 1990s and early 2000s (the "Thick Database" pattern). 

Today, the industry has almost universally shifted to the "Thin Database / Thick Application" pattern, keeping domain logic strictly in the backend code. However, the decision is still a series of sharp engineering trade-offs.

## The Pros of Stored Procedures

### 1. Absolute Performance (Zero Network Latency)
When logic runs in a stored procedure, the code executes directly inside the database process, physically right next to the data on the SSD. 
If a complex calculation requires reading 5 million rows, evaluating them, and writing back 500 rows, doing this in Java requires pulling 5 million rows across the network cable. Doing it in a Stored Procedure requires 0 bytes sent across the network. The performance difference is astronomical.

### 2. Centralized Consistency Across Multiple Clients
If an enterprise has a C# desktop app, a Python web backend, and a legacy Excel integration all hitting the same database, where do you put the tax-calculation logic? If you put it in the apps, you have to write and maintain the exact same tax logic in C#, Python, and VBA. If you put it in a stored procedure (`sp_CalculateTax`), all three clients simply call the procedure, guaranteeing universal consistency.

### 3. Security and Principle of Least Privilege
You can revoke all `INSERT` and `UPDATE` permissions on the actual database tables, and only grant the application user `EXECUTE` permission on specific stored procedures. This guarantees that hackers (even if they find a SQL Injection flaw in the app) cannot arbitrarily drop tables or write corrupted data; they can only execute the strictly controlled business logic the DBA defined.

---

## The Cons of Stored Procedures (Why the Industry Moved Away)

### 1. Testing is a Nightmare
Writing automated Unit Tests for Java or Python code is trivial and takes milliseconds using tools like JUnit or Jest. Writing automated unit tests for Stored Procedures requires standing up a real database instance, seeding it with fake state, executing the procedure, and tearing the state down. It is inherently slow, flaky, and difficult to integrate into modern CI/CD pipelines.

### 2. Vendor Lock-In
SQL is standardized, but Procedural SQL is absolutely not. 
- Oracle uses `PL/SQL`.
- PostgreSQL uses `PL/pgSQL`.
- SQL Server uses `T-SQL`.
If you write 500,000 lines of complex domain logic in Oracle `PL/SQL`, and management decides Oracle's licensing fees are too high and wants to move to PostgreSQL, you have to completely rewrite the entire codebase from scratch.

### 3. Version Control and Deployment Friction
Application code lives in Git. It is easy to branch, review, and rollback. Stored Procedures live as state inside the database engine. While you *can* script them into Git (using tools like Flyway or Liquibase), executing a rollback if a procedure breaks production is significantly more dangerous and complex than simply reverting a Docker container tag.

### 4. Poor Developer Tooling and Debugging
Modern IDEs (IntelliJ, VS Code) offer incredible refactoring tools, step-through debuggers, and static typing analysis for application languages. Debugging a 5,000-line stored procedure that failed silently usually involves writing `PRINT` or `RAISE NOTICE` statements and scouring database logs.

### 5. Scaling Costs (The Death Blow)
If your application logic is CPU-intensive (e.g., calculating complex pricing models), and you put it in a Stored Procedure, you are burning database CPU cycles. 
- **Application Servers** (Node.js) are stateless and "cheap" to scale horizontally—just spin up 50 more AWS EC2 instances. 
- **Database Servers** are stateful and incredibly expensive to scale. If your Stored Procedures max out your database CPU, you have to buy a bigger physical database server, which costs exponentially more money.

## Conclusion
Use **Stored Procedures** exclusively for massive, batch-processing data manipulations where the network latency of pulling the data into application memory would be catastrophic (e.g., overnight ETL jobs, generating massive financial reports).

Keep **Domain Logic** in the application layer (Java, Go, Python) for day-to-day operations so it can be easily unit tested, horizontally scaled, and debugged with modern tooling.