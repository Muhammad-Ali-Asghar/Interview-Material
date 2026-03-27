type: Atomic_Note
tags: [databases, devops, stored-procedures, database-migrations]
links: ["[[20260316_Databases_and_NoSQL]]", "[[Index_Database_Refactoring]]"]

# Updating Existing Stored Procedures

> Context: How do you safely and systematically update existing stored procedures in a production database?

From the perspective of Pramod Sadalage and Scott Ambler (authors of *Refactoring Databases*), updating a stored procedure requires treating it fundamentally differently than a database table. A table holds *state* (data) that must be migrated or transformed carefully. A stored procedure is merely *behavior* (code) resting inside the database engine.

Therefore, stored procedures must be treated as application code: version-controlled, tested, and deployed via automation, not manual execution.

## The Mechanisms of Updating

### 1. The Raw SQL (`CREATE OR REPLACE`)
To physically update a stored procedure, you execute a script using the `CREATE OR REPLACE PROCEDURE` (or `ALTER PROCEDURE` depending on the SQL dialect) syntax.
- **Why `REPLACE` or `ALTER` instead of `DROP` and `CREATE`?** If you `DROP` a procedure, you often lose the permission grants/roles associated with it, and it can briefly break active database connections that attempt to call it during the milliseconds before it is recreated. 

### 2. State-Based Deployment (Declarative)
In this model (popularized by SQL Server Data Tools / SSDT or dbt), you store the exact desired state of the stored procedure in a Git repository (e.g., `sp_GetUsers.sql`).
- When the CI/CD pipeline runs, a tool compares the `.sql` file in Git against the live database schema.
- The tool automatically generates the `ALTER PROCEDURE` script and applies it.

### 3. Migration-Based Deployment (Imperative)
In this model (using tools like Flyway or Liquibase), you write explicit, versioned scripts (e.g., `V2.1__Update_GetUsers_SP.sql`).
- The script explicitly contains the `CREATE OR REPLACE PROCEDURE` command.
- The migration runner executes it once. If the procedure needs updating again next month, you create `V2.5__Update_GetUsers_SP_Again.sql`.

## The Zero-Downtime Rule: Handling Signature Changes

The true danger in updating a stored procedure isn't changing the internal `SELECT` logic—it is changing the **signature** (adding, removing, or renaming input parameters). 

If you add a new mandatory parameter `is_active` to `sp_GetUsers`, the moment that procedure is updated in production, your running application (which doesn't know about `is_active` yet) will crash with a "missing parameter" error.

To solve this, Sadalage's evolutionary database design requires the **Expand and Contract Pattern**:

### Phase 1: Expand (Deploy the DB)
1. You *do not* alter the existing procedure.
2. You create a entirely new procedure: `sp_GetUsers_v2` (which takes the new `is_active` parameter).
3. (Optional) You can update the old `sp_GetUsers` to act as a wrapper that internally calls `sp_GetUsers_v2(..., is_active = TRUE)` to avoid duplicating logic.
4. Deploy the database changes. Now both the old app and the new app can function.

### Phase 2: Migrate (Deploy the App)
Update the application code to call `sp_GetUsers_v2`. Deploy the application.

### Phase 3: Contract (Cleanup)
Days or weeks later, in a future database migration, you execute `DROP PROCEDURE sp_GetUsers;` to remove the deprecated version once you are mathematically certain no legacy clients are still calling it.