type: Atomic_Note
tags: [databases, sql, stored-procedures, mysql]
links: ["[[20260316_Updating_Stored_Procedures]]", "[[Index_SQL_Syntax]]"]

# Why Stored Procedures Require Custom Delimiters

> Context: Why can't we use the default semicolon (`;`) delimiter when defining a stored procedure in SQL (specifically MySQL/MariaDB)?

From the perspective of database driver parsers and SQL interpreter design, the semicolon (` ; `) is the universal symbol for "end of statement." 

When you send a block of SQL to the database engine via a command-line client or a script, the client parses the text. Every time it hits a `;`, it says: *"Aha! This is a complete command. I will now execute it immediately."*

This creates a massive syntax collision when writing Stored Procedures.

## The Collision Problem

A Stored Procedure is essentially a single SQL command (`CREATE PROCEDURE ...`) that *contains* multiple smaller SQL commands inside its body.

Look at this standard MySQL procedure definition:

```sql
CREATE PROCEDURE GetUserCount()
BEGIN
    SELECT COUNT(*) FROM users;  -- This is a statement INSIDE the procedure
    SELECT "Done";               -- This is another statement INSIDE the procedure
END;                             -- This ends the procedure creation
```

If you execute this script in a MySQL client using the default delimiter (`;`), the client reads the script character by character. 
The moment it reaches the semicolon after `FROM users;`, the client thinks: *"I found the end of the statement! I must execute this right now!"*

It immediately sends this broken, half-finished command to the server:
```sql
CREATE PROCEDURE GetUserCount()
BEGIN
    SELECT COUNT(*) FROM users;
```

The database server receives this fragment, realizes there is no `END` block to close the `BEGIN`, and immediately throws a **Syntax Error** (e.g., `ERROR 1064 (42000): You have an error in your SQL syntax`). 

It never even attempts to read the second `SELECT` or the `END;`.

## The Solution: Changing the Delimiter

To fix this, we have to temporarily tell the SQL client: *"Hey, stop looking for semicolons. I am going to use a different symbol to mark the end of my commands for a minute."*

We usually change it to `//` or `$$`.

```sql
DELIMITER $$  -- Tell the client that $$ is the new end-of-statement marker

CREATE PROCEDURE GetUserCount()
BEGIN
    -- The client sees this semicolon, but ignores it because the delimiter is now $$
    SELECT COUNT(*) FROM users;  
    SELECT "Done";
END $$  -- The client sees $$, realizes the command is done, and sends the ENTIRE block to the server!

DELIMITER ; -- Reset the delimiter back to normal for the rest of the script
```

### Why does the server understand the inner semicolons?
Because the `DELIMITER` command is a **client-side command** (used by the MySQL command-line tool, MySQL Workbench, DBeaver, etc.). 

By changing the delimiter to `$$`, the client packages the *entire* `CREATE PROCEDURE ... END` block into one giant string and sends it to the MySQL server engine. 

Once the server engine receives that complete block, it parses it. The server engine inherently understands that semicolons *inside* a `BEGIN ... END` block are just separating the internal logic of the procedure it is compiling, not ending the `CREATE PROCEDURE` statement itself.