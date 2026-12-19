# Database Components

## Core components

| Component | Role |
|---|---|
| Query interface and protocol | Receives SQL or model-specific requests from clients |
| Parser and optimizer | Checks query structure and selects a likely execution plan |
| Execution engine | Carries out reads, writes, and transaction operations |
| Storage engine | Organizes table data, indexes, and low-level persistence |
| Buffer pool or cache | Keeps frequently used pages in memory to reduce disk access |
| Transaction and lock manager | Coordinates concurrent operations and isolation |
| Log manager | Records changes needed for recovery and durability |
| Catalog and schema | Tracks tables, columns, indexes, constraints, and metadata |
| Access control | Authenticates users and enforces privileges |
| Backup and recovery tools | Create recoverable copies and support restoration |

## Database objects

- **Table:** A structured set of rows and columns in a relational database.
- **Row:** One record, such as one student.
- **Column:** One attribute, such as a student's email.
- **Primary key:** A value or set of values that uniquely identifies a row.
- **Foreign key:** A constraint linking a value to a key in another table.
- **Index:** A structure that can speed up selected queries.
- **View:** A saved query presented as a virtual table.

## How components work together

When a client sends a query, the parser validates it and the optimizer evaluates possible plans. The execution engine uses the storage engine to fetch or modify pages, while the transaction manager coordinates concurrent work. Logs support recovery; access control determines which operations the client may perform.

## MySQL note

MySQL supports multiple storage engines. InnoDB is the default in current MySQL releases and supports transactions, foreign keys, and crash recovery. Engine capabilities and behavior should be checked against the version and configuration in use.

## Practical design tips

- Use primary keys to identify records reliably.
- Add constraints for important data rules where possible.
- Add indexes to support measured access patterns.
- Avoid storing every kind of content in the same structure if access needs differ.
- Monitor logs, storage growth, and query performance.

## Takeaway

Database behavior is produced by cooperating components. Knowing their roles makes performance and reliability problems easier to investigate.
