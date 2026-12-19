# Challenges, Interview Questions, and Audience Quiz

## Common database challenges

| Challenge | Why it matters | Common response |
|---|---|---|
| Growing data volume | Storage and queries may become slower or more expensive | Measure growth, tune queries, archive by policy, scale when justified |
| Concurrent updates | Users may act on the same record simultaneously | Use transactions, constraints, and appropriate locking |
| Poor query performance | Large scans or inefficient joins increase latency | Inspect query plans, optimize access patterns, add targeted indexes |
| Data loss or corruption | Service outages can interrupt business | Maintain separate backups and test restores |
| Unauthorized access | Sensitive data may be exposed or changed | Apply least privilege, secure secrets, audit access |
| Distributed consistency | Multiple systems may temporarily disagree | Define ownership, retries, idempotency, and reconciliation |

## Five technical interview questions with answers

### 1. What is the difference between a primary key and a foreign key?

A primary key uniquely identifies a row in its table. A foreign key references a key in another table and can enforce referential integrity, such as ensuring an enrollment refers to an existing student.

### 2. What is an index, and what is its trade-off?

An index is an auxiliary structure that can help the database locate or order rows efficiently. It consumes storage and can slow writes because the index must also be maintained. Indexes should support actual query patterns.

### 3. What do the ACID properties mean?

Atomicity means all-or-nothing transaction behavior; consistency preserves defined rules; isolation controls interference between concurrent transactions; durability means committed changes persist according to the database's guarantees.

### 4. How can an application reduce SQL injection risk?

Use parameterized queries so values are sent separately from SQL text. Also apply least privilege, validate input for business rules, and avoid exposing database credentials. Escaping alone is not a replacement for parameterization.

### 5. What is the difference between a backup and replication?

A backup is a recoverable copy retained for restoration, including after accidental deletion or corruption. Replication copies changes to another system and can support availability or reads, but may also copy unwanted changes; it is not a backup replacement.

## Five audience challenge questions

Choose one answer for each question. Answers are provided below.

### 1. Which SQL command retrieves rows from a table?

- A. `SELECT`
- B. `INSERT`
- C. `DELETE`

### 2. What uniquely identifies each row in a table?

- A. A view
- B. A primary key
- C. A connection pool

### 3. Which practice is the best defense against SQL injection for query values?

- A. Put user input directly into the SQL string
- B. Use a parameterized query
- C. Give the application administrator privileges

### 4. What is a common purpose of a database index?

- A. Improve selected lookup or sorting operations
- B. Replace the need for backups
- C. Encrypt every database column automatically

### 5. Which statement about SQL and NoSQL is accurate?

- A. Every NoSQL database uses the same data model
- B. Relational databases cannot store transactions
- C. NoSQL includes several data models, and the best choice depends on requirements

## Answer key

| Question | Answer | Explanation |
|---|---|---|
| 1 | A | `SELECT` reads data from one or more tables. |
| 2 | B | A primary key identifies a row uniquely. |
| 3 | B | Parameterization keeps user-provided values separate from SQL syntax. |
| 4 | A | An index can speed up supported queries, with storage and write costs. |
| 5 | C | NoSQL refers to multiple database models, each with different trade-offs. |

## Takeaway

Strong database work combines correct data modeling with safe access, measured performance work, tested recovery, and a clear understanding of trade-offs.
