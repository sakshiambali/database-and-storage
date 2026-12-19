# How a Database Works

## The request lifecycle

A typical database request passes through several stages:

1. A client submits a query through a driver or database protocol.
2. The server authenticates the connection and checks permissions.
3. The parser validates query syntax and resolves referenced objects.
4. The optimizer chooses an execution plan, using available indexes and statistics.
5. The execution engine reads or modifies records.
6. For a transaction, the DBMS applies its configured consistency and durability mechanisms.
7. The result or error is sent back to the client.

## Read request example

```sql
SELECT student_id, full_name
FROM students
WHERE student_id = 1001;
```

If `student_id` is a primary key, MySQL can use its index to locate the matching row without scanning the entire table. The engine retrieves the selected columns and returns them to the client.

## Write request example

```sql
UPDATE students
SET email = 'amina.new@example.edu'
WHERE student_id = 1001;
```

The database checks permissions and constraints, finds the target row, records changes using its storage and logging mechanisms, and reports how many rows changed. A well-scoped `WHERE` clause is important: without it, every row may be updated.

## Transactions and ACID

Relational systems commonly provide ACID transaction properties:

| Property | Meaning |
|---|---|
| Atomicity | A transaction succeeds as a unit or is rolled back |
| Consistency | Valid rules are preserved when a transaction completes |
| Isolation | Concurrent transactions are controlled to limit interference |
| Durability | Committed changes survive failures according to the system's guarantees |

Exact isolation and durability behavior depends on the database engine and configuration.

## Indexes and query plans

An index is an additional data structure that can speed up selected lookups and sorts. It also consumes storage and adds work to inserts, updates, and deletes. The query optimizer estimates possible plans; developers can inspect execution plans and measure representative queries instead of adding indexes blindly.

## Simplified flow

```mermaid
flowchart LR
    C[Client application] -->|SQL request| A[Authentication and permissions]
    A --> P[Parser and optimizer]
    P --> E[Execution engine]
    E <--> S[Buffer pool and storage engine]
    E --> R[Result or error]
    R --> C
```

## Takeaway

A database is an active request-processing system. Query design, indexes, transaction boundaries, permissions, and storage configuration all affect its behavior.
