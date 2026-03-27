type: Atomic_Note
tags: [databases, sql, normalization, relational-algebra, data-modeling]
links: ["[[20260316_Databases_and_NoSQL]]", "[[Index_Database_Internals]]"]

# Database Normalization (Explained with Examples)

> Context: What is Database Normalization, what are the normal forms, and how is it applied in practice to a flawed table?

From the perspective of **Edgar F. Codd** (the IBM computer scientist who invented the Relational Model in 1970), data should be modeled mathematically to prevent structural anomalies. Normalization is the process of organizing data to eliminate redundancy and prevent inconsistent dependencies.

If a database is not normalized, it suffers from three massive flaws:
1. **Insertion Anomalies:** You cannot add a new Teacher to the database until they are assigned a Student.
2. **Update Anomalies:** If a Teacher changes their email address, you have to update 5,000 rows. If you miss one, the data is corrupted.
3. **Deletion Anomalies:** If you delete the only Student enrolled in "Biology 101", you accidentally delete the entire existence of the "Biology 101" course and its Teacher.

To fix this, we pass the data through the "Normal Forms". 
The golden rule of normalization is: *"Every non-key attribute must depend on the key, the whole key, and nothing but the key, so help me Codd."*

---

## The Problem: Unnormalized Form (UNF)

Imagine an unnormalized Excel spreadsheet tracking students and their classes.

| StudentID | StudentName | Courses              | InstructorName | InstructorEmail  |
|-----------|-------------|----------------------|----------------|------------------|
| 1         | Alice       | Math 101, Science 101| Dr. Smith      | smith@uni.edu    |
| 2         | Bob         | Math 101             | Dr. Smith      | smith@uni.edu    |

*Flaws:* The `Courses` column holds multiple values (a list). `Dr. Smith`'s email is duplicated. 

---

## 1st Normal Form (1NF): Atomicity

**The Rule:** Each cell must contain a single, atomic value. No repeating groups or arrays allowed.

*How we fix it:* We split Alice's courses into multiple rows. Because `StudentID` alone is no longer unique (Alice appears twice), the Primary Key becomes a Composite Key: `(StudentID, Course)`.

| **StudentID** | StudentName | **Course**    | InstructorName | InstructorEmail  |
|---------------|-------------|---------------|----------------|------------------|
| **1**         | Alice       | **Math 101**  | Dr. Smith      | smith@uni.edu    |
| **1**         | Alice       | **Science 101**| Dr. Jones      | jones@uni.edu    |
| **2**         | Bob         | **Math 101**  | Dr. Smith      | smith@uni.edu    |

*(Note: The bold columns are the Primary Key).*

---

## 2nd Normal Form (2NF): No Partial Dependencies

**The Rule:** Must be in 1NF, AND all non-key attributes must depend on the *entire* Primary Key, not just a part of it. 

*The Flaw in 1NF:* Look at `StudentName`. It depends on `StudentID`, but it has absolutely nothing to do with the `Course`. This is a "Partial Dependency" because it only depends on half of our Composite Key.

*How we fix it:* We break it into two tables. One for Students, and one to map Students to Courses.

**Table 1: Students**
| **StudentID** | StudentName |
|---------------|-------------|
| **1**         | Alice       |
| **2**         | Bob         |

**Table 2: Student_Courses**
| **StudentID** | **Course**    | InstructorName | InstructorEmail  |
|---------------|---------------|----------------|------------------|
| **1**         | **Math 101**  | Dr. Smith      | smith@uni.edu    |
| **1**         | **Science 101**| Dr. Jones      | jones@uni.edu    |
| **2**         | **Math 101**  | Dr. Smith      | smith@uni.edu    |

---

## 3rd Normal Form (3NF): No Transitive Dependencies

**The Rule:** Must be in 2NF, AND no non-key attribute can depend on another non-key attribute. *(Nothing but the key).*

*The Flaw in 2NF:* Look at `InstructorEmail`. Does an instructor's email address depend on the `Course`? No. The email depends on the `InstructorName`. The `Course` dictates the `InstructorName`, and the `InstructorName` dictates the `InstructorEmail`. This "chain" is a Transitive Dependency, and it causes Update Anomalies (if Dr. Smith changes his email, we have to update 2 rows).

*How we fix it:* We break the Instructors/Courses out into their own tables.

**Table 2: Student_Courses (Updated mapping table)**
| **StudentID** | **CourseID** |
|---------------|--------------|
| **1**         | **C1**       |
| **1**         | **C2**       |
| **2**         | **C1**       |

**Table 3: Courses**
| **CourseID** | CourseName   | InstructorID |
|--------------|--------------|--------------|
| **C1**       | Math 101     | I-99         |
| **C2**       | Science 101  | I-88         |

**Table 4: Instructors**
| **InstructorID** | InstructorName | InstructorEmail  |
|------------------|----------------|------------------|
| **I-99**         | Dr. Smith      | smith@uni.edu    |
| **I-88**         | Dr. Jones      | jones@uni.edu    |

## Conclusion
We started with a single messy spreadsheet. We ended up with 4 pristine tables: `Students`, `Courses`, `Instructors`, and `Student_Courses`. 
- If Alice changes her name, we update 1 row. 
- If Dr. Smith changes his email, we update 1 row. 
- If Bob drops Math 101, Dr. Smith and the Math course are not accidentally deleted from the database. 
**This is the mathematical perfection of 3NF.**