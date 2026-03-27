type: Atomic_Note
tags: [databases, sql, mysql, postgresql, data-structures]
links: ["[[20260316_Databases_and_NoSQL]]", "[[Index_SQL_Syntax]]"]

# Data Structures (Lists/Arrays) in SQL

> Context: Can I declare and use lists, arrays, or other standard programming data structures inside MySQL or other relational databases?

From the perspective of C.J. Date (a pioneer of relational database theory) and Michael Stonebraker (creator of PostgreSQL), SQL was intentionally designed to lack procedural data structures like "Lists" or "Arrays." 

In relational algebra, **a Table is your List**. 

However, modern database engines have diverged wildly on how strictly they enforce this. Whether you can use an array depends entirely on which database you are using.

## 1. The PostgreSQL Way (Native Support)
PostgreSQL is an Object-Relational Database. It has deep, native support for advanced data structures directly inside SQL and its procedural language (PL/pgSQL).
- **Arrays:** You can declare and iterate over arrays easily.
  ```plpgsql
  DECLARE
      my_list integer[] := '{1, 2, 3, 4, 5}';
      item integer;
  BEGIN
      FOREACH item IN ARRAY my_list
      LOOP
          RAISE NOTICE 'Item: %', item;
      END LOOP;
  END;
  ```
- **Dictionaries/Hashes:** You can use the `HSTORE` extension or the native `JSONB` data type to store and query key-value pairs at lightning speed.

## 2. The MySQL Way (No Native Support)
MySQL is strictly relational and historically very rigid. **MySQL does not have an "Array" or "List" data type** for variables in stored procedures. 

If you need a list in MySQL, you have to use one of three workarounds:

### Workaround A: JSON Arrays (Modern, MySQL 5.7+)
You can declare a JSON variable and use MySQL's built-in JSON functions to extract elements.
```sql
DECLARE my_list JSON DEFAULT '[1, 2, 3]';
DECLARE list_length INT DEFAULT JSON_LENGTH(my_list);
DECLARE current_item INT;
DECLARE i INT DEFAULT 0;

WHILE i < list_length DO
    SET current_item = JSON_EXTRACT(my_list, CONCAT('$[', i, ']'));
    -- Do something with current_item
    SET i = i + 1;
END WHILE;
```

### Workaround B: Temporary Tables (The "SQL" Way)
Since SQL is built to query tables, the most performant and "relational" way to handle a list of items is to insert them into a temporary table in memory, and then use a `CURSOR` or a `SELECT` statement to loop through them.
```sql
CREATE TEMPORARY TABLE temp_list (id INT);
INSERT INTO temp_list VALUES (1), (2), (3);

-- Now you can JOIN this table, or use a Cursor to iterate over it!
SELECT * FROM users WHERE id IN (SELECT id FROM temp_list);
```

### Workaround C: Comma-Separated Strings (The Hack)
A very common (but generally frowned upon) hack in older MySQL codebases is passing a comma-separated string (`'1,2,3'`) and using the `FIND_IN_SET()` function.
```sql
SET @my_list = '1,2,3';
SELECT * FROM users WHERE FIND_IN_SET(id, @my_list) > 0;
```

## Summary
If you are doing heavy procedural logic that requires arrays, queues, and dictionaries, **PostgreSQL** is drastically superior. If you are stuck in **MySQL**, you must reshape your thinking: instead of "I need to loop over an array in memory," think "I need to insert these values into a Temporary Table and run a JOIN."