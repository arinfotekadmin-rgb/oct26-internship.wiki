## Learning Outcomes

By the end of this guide, you should be able to:

1. Explain what PostgreSQL is and why relational databases are used.
2. Understand databases, tables, rows, columns, and data types.
3. Create a database and tables.
4. Insert, read, update, and delete records using SQL.
5. Filter, sort, and group query results.
6. Use primary keys, foreign keys, and constraints.
7. Join related tables.
8. Understand basic transactions and indexes.
9. Connect to PostgreSQL using `psql` or a database GUI.
10. Recognise safe practices for database credentials and production data.

## Prerequisites

You do not need advanced programming knowledge. It helps to understand:

- Basic computer file and folder operations.
- Tables and rows in a spreadsheet.
- Simple programming concepts such as values, strings, and numbers.

This guide uses SQL examples that can be practised in PostgreSQL.

---

# 1. What Is PostgreSQL?

**PostgreSQL** (often called **Postgres**) is a powerful, open-source relational database management system (RDBMS). It stores data in structured tables and supports SQL (Structured Query Language) for creating, reading, updating, and deleting data.

Examples of data that AR INFOTEK might store include:

- Students and interns.
- Training courses and workshops.
- Course registrations.
- Attendance records.
- Invoices and payments.
- Certificates and completion status.

PostgreSQL is a database server. It is different from a frontend webpage or a backend application.

## 1.1 Where PostgreSQL fits in a web application

A typical AR INFOTEK web application might use:

```text
Browser
   |
   v
React frontend
   |
   | HTTPS API request
   v
Node.js + Express backend
   |
   | Database connection
   v
PostgreSQL database (for example, Neon)
```

- **React** displays the user interface.
- **Node.js + Express** receives requests, checks permissions, applies business rules, and queries the database.
- **PostgreSQL** stores persistent data.
- **Neon** is a hosted PostgreSQL service. It provides a PostgreSQL database without requiring you to manage the database server yourself.

A browser frontend should not connect directly to PostgreSQL with database credentials. Database credentials belong on the server, not in frontend JavaScript.

## 1.2 PostgreSQL vs. SQL

| Term | Meaning |
|---|---|
| PostgreSQL | Database software that stores and manages data |
| SQL | Language used to communicate with a relational database |
| Database | A collection of related database objects and data |
| Table | Data arranged in rows and columns |
| Query | An SQL statement sent to the database |
| `psql` | PostgreSQL's interactive command-line client |
| Database driver | Software used by an application to connect to PostgreSQL |

---

# 2. Install or Access PostgreSQL

You can practise using either a local PostgreSQL installation or a hosted PostgreSQL database. Do not expose database credentials when connecting to a hosted database.

## Option A — Local PostgreSQL on Windows

1. Visit the official PostgreSQL download page: https://www.postgresql.org/download/windows/
2. Follow the official installer instructions.
3. During installation, note the database username, password, port, and installation settings you choose.
4. The common default port is `5432`, but your installation may use a different port.
5. If the installer offers pgAdmin, you can use it as a graphical database management tool.

After installation, open **SQL Shell (`psql`)** or a terminal with `psql` available.

Typical connection prompts may ask for:

- Server: `localhost`
- Database: `postgres`
- Port: `5432`
- Username: your PostgreSQL role, often `postgres`
- Password: the password you set during installation

These are common local defaults, not guaranteed values. Use your own installation settings.

## Option B — Use a hosted PostgreSQL database

A hosted provider such as Neon can create a PostgreSQL database online. Use the provider's dashboard to create a project and retrieve its connection details.

- Keep the database connection string private.
- Do not put it in frontend JavaScript or commit it to a public Git repository.
- Use a server-side environment variable for application deployment.
- Use least-privilege database roles for applications.

For beginners, the SQL in this guide can be run using `psql` or a database query editor.

## 2.1 Verify the connection

In `psql`, run:

```sql
SELECT version();
```

PostgreSQL returns version information.

You can also run:

```sql
SELECT current_database(), current_user, CURRENT_TIMESTAMP;
```

This shows the current database, connected role, and current timestamp.

---

# 3. Essential Database Concepts

Imagine a training centre storing information about students and courses.

## 3.1 Table, row, and column

A table named `students` might look like this:

| student_id | full_name | email |
|---:|---|---|
| 1 | Kavya Raman | kavya@example.com |
| 2 | Arun Kumar | arun@example.com |
| 3 | Meena Das | meena@example.com |

- A **table** is the whole collection (`students`).
- A **row** represents one record (one student).
- A **column** represents one attribute (`full_name` or `email`).
- A **primary key** uniquely identifies a row (`student_id`).

## 3.2 Relational data

Instead of copying a course title into every student record, we can store courses in a separate table and connect student registrations to courses using IDs.

This reduces repeated data and makes updates more consistent.

---

# 4. SQL Command Categories

SQL statements are often grouped into broad categories.

| Category | Purpose | Examples |
|---|---|---|
| DDL — Data Definition Language | Create or change database structures | `CREATE`, `ALTER`, `DROP` |
| DML — Data Manipulation Language | Add, change, or remove rows | `INSERT`, `UPDATE`, `DELETE` |
| DQL — Data Query Language | Read data | `SELECT` |
| DCL — Data Control Language | Manage permissions | `GRANT`, `REVOKE` |
| TCL — Transaction Control Language | Control transactions | `BEGIN`, `COMMIT`, `ROLLBACK` |

These labels are a useful learning convention. SQL standards and documentation may classify statements somewhat differently.

---

# 5. Create a Practice Database

The examples in this guide use a small database for students, courses, and registrations.

## 5.1 Create a database

Run this statement while connected to a different database, such as the default `postgres` database:

```sql
CREATE DATABASE arinfotek_training;
```

Connect to the new database.

In `psql`, use the meta-command:

```text
\c arinfotek_training
```

Note: `\c` is a `psql` command, not standard SQL. In a GUI, choose `arinfotek_training` as the active database or open a query editor connected to it.

If the database already exists, do not create it again. Connect to the existing database instead.

## 5.2 Create the students table

```sql
CREATE TABLE students (
    student_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    date_of_birth DATE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### Understand the definition

| SQL element | Meaning |
|---|---|
| `CREATE TABLE students` | Creates a table named `students` |
| `student_id` | Column that identifies each student |
| `INTEGER` | Whole-number data type |
| `GENERATED ALWAYS AS IDENTITY` | Generates ID values automatically |
| `PRIMARY KEY` | Requires a unique, non-null row identifier |
| `VARCHAR(100)` | Text up to 100 characters |
| `NOT NULL` | Value is required |
| `UNIQUE` | Duplicate values are not allowed |
| `DATE` | Calendar date |
| `TIMESTAMPTZ` | Timestamp with time-zone-aware semantics |
| `DEFAULT CURRENT_TIMESTAMP` | Uses the current timestamp when omitted |

In PostgreSQL, `TIMESTAMPTZ` stores an instant in time and displays it according to the session time zone; it does not retain the original named time zone entered by the user.

## 5.3 Create the courses table

```sql
CREATE TABLE courses (
    course_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    course_name VARCHAR(150) NOT NULL,
    duration_days INTEGER NOT NULL CHECK (duration_days > 0),
    fee NUMERIC(10, 2) NOT NULL CHECK (fee >= 0),
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);
```

Important details:

- `NUMERIC(10, 2)` is suitable for exact decimal amounts such as course fees.
- `CHECK (duration_days > 0)` prevents zero or negative durations.
- `BOOLEAN` stores `TRUE`, `FALSE`, or `NULL` unless constrained otherwise.
- The `NOT NULL` constraints make `duration_days` and `fee` mandatory.

## 5.4 Create the registrations table

A student can register for a course. This relationship is stored in a third table.

```sql
CREATE TABLE registrations (
    registration_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    student_id INTEGER NOT NULL REFERENCES students(student_id),
    course_id INTEGER NOT NULL REFERENCES courses(course_id),
    registration_date DATE NOT NULL DEFAULT CURRENT_DATE,
    status VARCHAR(20) NOT NULL DEFAULT 'Registered'
        CHECK (status IN ('Registered', 'In Progress', 'Completed', 'Cancelled')),
    UNIQUE (student_id, course_id)
);
```

This table contains two foreign keys:

- `student_id` refers to a row in `students`.
- `course_id` refers to a row in `courses`.

The `UNIQUE (student_id, course_id)` constraint prevents the same student from registering for the same course more than once in this simple model.

---

# 6. Insert Data with `INSERT`

Use `INSERT INTO` to add rows to a table.

## 6.1 Insert students

```sql
INSERT INTO students (full_name, email, date_of_birth)
VALUES
    ('Kavya Raman', 'kavya@example.com', '2004-05-12'),
    ('Arun Kumar', 'arun@example.com', '2003-11-20'),
    ('Meena Das', 'meena@example.com', '2004-02-08');
```

Because `student_id` is an identity column, PostgreSQL generates its values automatically.

## 6.2 Insert courses

```sql
INSERT INTO courses (course_name, duration_days, fee)
VALUES
    ('Frontend Web Development', 5, 3500.00),
    ('Python Web Development', 5, 4000.00),
    ('Git and GitHub Fundamentals', 2, 1500.00);
```

## 6.3 Insert registrations

First, look at the IDs generated in your database:

```sql
SELECT student_id, full_name FROM students;
SELECT course_id, course_name FROM courses;
```

If the IDs are `1`, `2`, and `3` as expected in a fresh practice database, you can insert:

```sql
INSERT INTO registrations (student_id, course_id, status)
VALUES
    (1, 1, 'Registered'),
    (2, 2, 'In Progress'),
    (3, 1, 'Completed');
```

If your generated IDs differ, substitute the actual IDs returned by your `SELECT` queries. Do not assume IDs are always sequential or start at `1`.

### Return inserted rows

PostgreSQL supports `RETURNING`:

```sql
INSERT INTO students (full_name, email)
VALUES ('Nila Kumar', 'nila@example.com')
RETURNING student_id, full_name, email;
```

This returns the inserted row, including the generated ID.

---

# 7. Read Data with `SELECT`

`SELECT` retrieves data from a table.

## 7.1 Select all columns

```sql
SELECT * FROM students;
```

`*` means all columns. It is convenient for practice, but in application code it is often clearer to name the columns you need.

## 7.2 Select specific columns

```sql
SELECT full_name, email
FROM students;
```

## 7.3 Use a column alias

```sql
SELECT full_name AS student_name, email AS contact_email
FROM students;
```

`AS` gives a column a label in the query result. It does not rename the column in the table.

## 7.4 Remove duplicate values with `DISTINCT`

```sql
SELECT DISTINCT status
FROM registrations;
```

This lists each distinct registration status once.

---

# 8. Filter Rows with `WHERE`

`WHERE` chooses rows that meet a condition.

```sql
SELECT *
FROM courses
WHERE fee < 4000;
```

Useful operators:

| Operator | Meaning |
|---|---|
| `=` | Equal to |
| `<>` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |
| `AND` | Both conditions must be true |
| `OR` | At least one condition must be true |
| `NOT` | Negates a condition |
| `IN` | Matches one of the listed values |
| `BETWEEN` | Within an inclusive range |
| `LIKE` | Pattern matching |
| `IS NULL` | Tests whether a value is null |

Examples:

```sql
-- Courses costing at least 2,000
SELECT course_name, fee
FROM courses
WHERE fee >= 2000;

-- Active courses with a fee under 4,000
SELECT course_name, fee
FROM courses
WHERE is_active = TRUE AND fee < 4000;

-- Find a name containing 'Kumar'
SELECT full_name
FROM students
WHERE full_name LIKE '%Kumar%';

-- Courses with a fee in a range
SELECT course_name, fee
FROM courses
WHERE fee BETWEEN 1500 AND 4000;
```

`LIKE` is case-sensitive in PostgreSQL. For case-insensitive pattern matching, PostgreSQL also provides `ILIKE`.

## 8.1 Test for `NULL`

Use `IS NULL`, not `= NULL`:

```sql
SELECT full_name, date_of_birth
FROM students
WHERE date_of_birth IS NULL;
```

`NULL` represents a missing or unknown value. It is not the same as zero or an empty string.

---

# 9. Sort and Limit Results

## 9.1 Sort with `ORDER BY`

```sql
SELECT course_name, fee
FROM courses
ORDER BY fee ASC;
```

- `ASC`: ascending order.
- `DESC`: descending order.

Example:

```sql
SELECT course_name, fee
FROM courses
ORDER BY fee DESC, course_name ASC;
```

This sorts by fee from highest to lowest and then by course name for equal fees.

## 9.2 Limit the number of rows

```sql
SELECT *
FROM courses
ORDER BY fee DESC
LIMIT 2;
```

This returns up to two rows. Always use `ORDER BY` when you need a predictable top-N result.

---

# 10. Update and Delete Data Safely

## 10.1 Update a row

```sql
UPDATE courses
SET fee = 3750.00
WHERE course_name = 'Frontend Web Development';
```

The `WHERE` condition identifies the row or rows to update.

**Warning:** An `UPDATE` without a `WHERE` clause updates every row in the table.

## 10.2 Delete a row

```sql
DELETE FROM registrations
WHERE registration_id = 3;
```

**Warning:** A `DELETE` without a `WHERE` clause deletes all rows in the table.

### Safe practice before changing data

First, run a `SELECT` with the same condition:

```sql
SELECT *
FROM courses
WHERE course_name = 'Frontend Web Development';
```

Confirm that the selected rows are the ones you intend to change.

For important work, use a transaction and inspect the result before committing.

---

# 11. Aggregate Functions and Grouping

Aggregate functions calculate values across rows.

| Function | Purpose |
|---|---|
| `COUNT()` | Counts rows or non-null values |
| `SUM()` | Adds numeric values |
| `AVG()` | Calculates the average |
| `MIN()` | Finds the minimum |
| `MAX()` | Finds the maximum |

Examples:

```sql
-- Number of students
SELECT COUNT(*) AS total_students
FROM students;

-- Average course fee
SELECT AVG(fee) AS average_fee
FROM courses;

-- Lowest and highest fees
SELECT MIN(fee) AS lowest_fee, MAX(fee) AS highest_fee
FROM courses;
```

## 11.1 Use `GROUP BY`

Count registrations for each course:

```sql
SELECT
    course_id,
    COUNT(*) AS registration_count
FROM registrations
GROUP BY course_id;
```

To show course names as well, use a join:

```sql
SELECT
    c.course_name,
    COUNT(r.registration_id) AS registration_count
FROM courses AS c
LEFT JOIN registrations AS r
    ON r.course_id = c.course_id
GROUP BY c.course_id, c.course_name
ORDER BY registration_count DESC;
```

`LEFT JOIN` keeps courses that have no registrations. Their count is shown as `0`.

## 11.2 Filter groups with `HAVING`

```sql
SELECT
    course_id,
    COUNT(*) AS registration_count
FROM registrations
GROUP BY course_id
HAVING COUNT(*) >= 2;
```

- `WHERE` filters rows before grouping.
- `HAVING` filters groups after grouping.

---

# 12. Relationships and Joins

Relational databases store related information in different tables and connect it with keys.

## 12.1 Primary key

A primary key uniquely identifies each row.

```sql
student_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

A primary key must be unique and cannot be `NULL`.

## 12.2 Foreign key

A foreign key references a key in another table.

```sql
student_id INTEGER NOT NULL REFERENCES students(student_id)
```

It helps prevent a registration from referring to a student who does not exist.

## 12.3 `INNER JOIN`

An inner join returns rows that match in both tables.

```sql
SELECT
    s.full_name,
    c.course_name,
    r.status
FROM registrations AS r
INNER JOIN students AS s
    ON s.student_id = r.student_id
INNER JOIN courses AS c
    ON c.course_id = r.course_id;
```

This displays each registration with the student's name and course name.

## 12.4 `LEFT JOIN`

A left join returns all rows from the left table and matching rows from the right table. If no match exists, the right-side columns are `NULL`.

```sql
SELECT
    s.full_name,
    r.registration_id,
    r.status
FROM students AS s
LEFT JOIN registrations AS r
    ON r.student_id = s.student_id;
```

This includes students who have not registered for any course.

## 12.5 Why use table aliases?

In the query above:

- `s` is an alias for `students`.
- `r` is an alias for `registrations`.
- `c` is an alias for `courses`.

Aliases make queries shorter and clarify which table a column belongs to.

---

# 13. Constraints and Data Integrity

Constraints enforce rules on the data.

| Constraint | Purpose |
|---|---|
| `PRIMARY KEY` | Unique identifier for a row |
| `FOREIGN KEY` | Enforces a valid relationship |
| `NOT NULL` | Requires a value |
| `UNIQUE` | Prevents duplicate values |
| `CHECK` | Requires a condition to be true |
| `DEFAULT` | Supplies a value when one is not provided |

Example:

```sql
CREATE TABLE attendance (
    attendance_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    student_id INTEGER NOT NULL REFERENCES students(student_id),
    attendance_date DATE NOT NULL DEFAULT CURRENT_DATE,
    status VARCHAR(10) NOT NULL CHECK (status IN ('Present', 'Absent', 'Late')),
    UNIQUE (student_id, attendance_date)
);
```

This design ensures that:

- Every attendance row has a student.
- The status must be one of the permitted values.
- A student has at most one attendance record per date in this simple model.

Database constraints are important because they protect data integrity even when records are inserted by different applications.

---

# 14. Data Types to Know

| Type | Common use | Example |
|---|---|---|
| `INTEGER` | Whole numbers | `student_id` |
| `BIGINT` | Larger whole numbers | Large counters |
| `NUMERIC(10,2)` | Exact decimal amounts | Fees, invoice totals |
| `REAL` / `DOUBLE PRECISION` | Approximate floating-point numbers | Scientific calculations |
| `VARCHAR(n)` | Text with a declared maximum length | `course_name` |
| `TEXT` | Variable-length text | Descriptions |
| `BOOLEAN` | True/false state | `is_active` |
| `DATE` | Calendar date | `2026-10-15` |
| `TIME` | Time of day | `09:30:00` |
| `TIMESTAMPTZ` | Time-zone-aware instant | Event creation time |
| `JSONB` | Structured JSON data | Flexible metadata |
| `UUID` | Universally unique identifier | Public IDs |

For money-like amounts, `NUMERIC` is usually preferable to floating-point types because it stores decimal values exactly within its precision.

Do not store dates as ordinary text when a proper date or timestamp type is appropriate.

---

# 15. Transactions: `BEGIN`, `COMMIT`, and `ROLLBACK`

A transaction groups operations so they can be committed together or rolled back.

```sql
BEGIN;

UPDATE courses
SET fee = 3600.00
WHERE course_name = 'Frontend Web Development';

SELECT course_name, fee
FROM courses
WHERE course_name = 'Frontend Web Development';

COMMIT;
```

- `BEGIN` starts a transaction.
- `COMMIT` saves its changes.
- `ROLLBACK` cancels uncommitted changes in the transaction.

For practice, you can try:

```sql
BEGIN;

UPDATE courses
SET fee = 1.00
WHERE course_name = 'Frontend Web Development';

SELECT course_name, fee
FROM courses
WHERE course_name = 'Frontend Web Development';

ROLLBACK;
```

After `ROLLBACK`, the fee change is undone.

A transaction is useful when multiple database changes must succeed or fail as a unit. Always be careful when running transaction examples against real data.

---

# 16. Indexes: An Introduction

An **index** is a data structure PostgreSQL can use to find rows more efficiently. Indexes can improve read performance, but they take storage and add work to inserts, updates, and deletes.

PostgreSQL automatically creates indexes for primary-key and unique constraints. A separate index may help a column used frequently in filters or joins.

Example:

```sql
CREATE INDEX idx_registrations_student_id
ON registrations(student_id);
```

Before adding indexes to a production database, examine real query patterns and use `EXPLAIN` or `EXPLAIN ANALYZE` appropriately. Do not create an index on every column automatically.

---

# 17. Useful `psql` Commands

These commands work in the `psql` command-line client. They are not SQL statements and usually should not be entered into a GUI SQL query editor.

| Command | Purpose |
|---|---|
| `\l` | List databases |
| `\c arinfotek_training` | Connect to a database |
| `\dt` | List tables in the current search path |
| `\d students` | Describe a table |
| `\conninfo` | Show connection information |
| `\du` | List database roles |
| `\q` | Exit `psql` |

To run a SQL file using `psql` from a terminal:

```powershell
psql -U postgres -d arinfotek_training -f "C:\path\to\practice.sql"
```

Replace the username, database name, and file path with your actual values. You may be prompted for a password depending on your connection setup. Do not place a real password directly in a shared command or document.

---

# 18. Database Design Fundamentals

Before creating tables for a real application, decide what each table represents and how the tables relate.

For the training example:

```text
students
   |
   | one student can have many registrations
   v
registrations
   ^
   | each registration belongs to one course
   |
courses
```

A common beginner mistake is putting many course names into one `courses` text column inside `students`. That makes filtering, updates, and reporting harder.

A relational design uses separate tables and foreign keys. In more complex systems, consider additional requirements such as:

- Whether a student can retake a course.
- Whether a course has multiple batches.
- Whether registrations need payment or attendance records.
- Whether a record should be archived rather than deleted.
- Which actions each database role is allowed to perform.

Design should follow the application's real requirements rather than copying this simple example unchanged into production.

---

# 19. PostgreSQL Security Fundamentals

1. **Do not expose credentials.** Keep connection strings and passwords out of frontend code, public repositories, screenshots, and shared documents.
2. **Use environment variables on the server.** For a Node.js backend, read the database URL from a server-side environment variable such as `DATABASE_URL`.
3. **Use least privilege.** The application role should have only the permissions it needs.
4. **Use parameterised queries.** Do not build SQL by concatenating untrusted user input into query strings.
5. **Validate data.** Validate at the application boundary and enforce important rules using database constraints.
6. **Use encrypted connections.** Follow the hosting provider's connection guidance for TLS/SSL.
7. **Back up important data.** Understand the database provider's backup and recovery options.
8. **Do not use production data for beginner experiments.** Use a separate practice database.
9. **Be careful with destructive commands.** `DROP TABLE`, `TRUNCATE`, and unrestricted `DELETE` can remove data.
10. **Authentication is not authorisation.** Identifying a user is different from deciding what that user may access.

## 19.1 SQL injection: unsafe vs. safer pattern

Unsafe pattern in application code:

```javascript
// Do not do this with untrusted input.
const sql = "SELECT * FROM students WHERE email = '" + email + "'";
```

This constructs SQL by joining input into the statement, which can allow SQL injection.

Safer pattern with the `pg` Node.js package:

```javascript
const result = await pool.query(
  'SELECT student_id, full_name, email FROM students WHERE email = $1',
  [email]
);
```

The `$1` placeholder and parameter array keep the input separate from the SQL command. This is an example for a Node.js backend, not code to run in `psql` itself.

---

# 20. Connect PostgreSQL to a Node.js Backend (Conceptual)

A typical Node.js backend uses the `pg` package to communicate with PostgreSQL. The database connection should remain server-side.

Example pattern:

```javascript
import pg from 'pg';

const { Pool } = pg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: process.env.NODE_ENV === 'production'
    ? { rejectUnauthorized: true }
    : undefined,
});

export default pool;
```

This snippet is a starting pattern, not a complete deployment configuration. Configure TLS according to the actual database provider's documented requirements. Do not blindly disable certificate verification in production.

An API route could then query the database with parameterised SQL. The frontend should call the API, not the database directly.

For a hosted PostgreSQL service such as Neon, use the connection string from the provider dashboard and configure it as a server-side environment variable in the deployment platform. Never paste the connection string into a public React component or commit it to source control.


---

# 20a. Export PostgreSQL DB
---

```sql
pg_dump -U postgres -h localhost -p 1904 -d attendease --format=plain --no-owner --no-acl -f "c:\internship\db_backup.sql"
```

# 21. Practice Exercises

Use the `arinfotek_training` practice database.

## Beginner exercises

1. List every student.
2. Display only student names and email addresses.
3. List courses ordered from lowest fee to highest.
4. Find courses that cost more than `2000`.
5. Count the number of students.
6. Insert one additional student with a unique email.
7. Update a course fee using its `course_id`.
8. Find students whose date of birth is unknown.

## Intermediate exercises

9. List every registration with the student's name and course name.
10. Count registrations per course.
11. List students who have not registered for any course.
12. Add an `attendance` table with a foreign key to `students`.
13. Use a `CHECK` constraint to allow only `Present`, `Absent`, or `Late`.
14. Write an `UPDATE` statement inside a transaction and undo it using `ROLLBACK`.
15. Create an index on a column used frequently in a join.

## Challenge

16. Design a `batches` table and connect each course to its batches.
17. Design a `payments` table with an exact decimal amount, payment date, and status.
18. Explain how a student registration could be connected to an invoice.
19. Write a query that shows each course and its total registration count, including courses with no registrations.
20. Explain why a React frontend must not contain the database connection string.

---

# 22. Quick Reference

| Task | SQL |
|---|---|
| Create a table | `CREATE TABLE table_name (...);` |
| Insert a row | `INSERT INTO table_name (...) VALUES (...);` |
| Read rows | `SELECT column_name FROM table_name;` |
| Filter rows | `SELECT * FROM table_name WHERE condition;` |
| Sort rows | `SELECT * FROM table_name ORDER BY column_name;` |
| Update rows | `UPDATE table_name SET column_name = value WHERE condition;` |
| Delete rows | `DELETE FROM table_name WHERE condition;` |
| Count rows | `SELECT COUNT(*) FROM table_name;` |
| Group rows | `SELECT column_name, COUNT(*) FROM table_name GROUP BY column_name;` |
| Join tables | `SELECT ... FROM a JOIN b ON a.id = b.a_id;` |
| Start transaction | `BEGIN;` |
| Save transaction | `COMMIT;` |
| Undo uncommitted changes | `ROLLBACK;` |
| Create index | `CREATE INDEX index_name ON table_name(column_name);` |

Always inspect the condition for an `UPDATE` or `DELETE` before running it.

---

# 23. Recommended Learning Sequence

| Stage | Topic | Practice outcome |
|---|---|---|
| 1 | Database concepts | Explain tables, rows, and columns |
| 2 | Install/connect | Connect using `psql` or a query editor |
| 3 | Create tables | Define tables and data types |
| 4 | Insert data | Add sample students and courses |
| 5 | Select and filter | Query records with `SELECT` and `WHERE` |
| 6 | Sort and aggregate | Use `ORDER BY`, `COUNT`, and `GROUP BY` |
| 7 | Update and delete | Change data safely |
| 8 | Keys and constraints | Preserve data integrity |
| 9 | Joins | Query related records |
| 10 | Transactions and indexes | Understand reliability and performance |
| 11 | Security | Use parameterised queries and protect credentials |
| 12 | Backend integration | Understand how Node.js communicates with PostgreSQL |

---

# 24. Official References

- PostgreSQL documentation: https://www.postgresql.org/docs/
- PostgreSQL tutorial: https://www.postgresql.org/docs/current/tutorial.html
- PostgreSQL download for Windows: https://www.postgresql.org/download/windows/
- `psql` reference: https://www.postgresql.org/docs/current/app-psql.html
- PostgreSQL SQL commands: https://www.postgresql.org/docs/current/sql-commands.html
- Neon documentation: https://neon.tech/docs
- Node.js `pg` package: https://node-postgres.com/

---

# Final Checklist

Before marking this lesson complete, confirm that you can:

- [ ] Explain PostgreSQL and SQL.
- [ ] Connect to a PostgreSQL database.
- [ ] Create a database and tables.
- [ ] Choose suitable data types.
- [ ] Insert and retrieve rows.
- [ ] Filter and sort query results.
- [ ] Update and delete rows safely.
- [ ] Use primary keys, foreign keys, and constraints.
- [ ] Join students, registrations, and courses.
- [ ] Use aggregate functions and `GROUP BY`.
- [ ] Explain transactions and indexes.
- [ ] Use parameterised queries in application code.
- [ ] Keep database credentials on the server.
- [ ] Explain how PostgreSQL fits into an AR INFOTEK web application.

**End of Documentation — AR INFOTEK PostgreSQL Fundamentals**
