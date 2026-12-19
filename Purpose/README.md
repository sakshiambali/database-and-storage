# Purpose of Databases and Storage

## Why use a database?

Applications need dependable ways to preserve information and make it useful. A database provides organized access for multiple users and services without requiring every application to invent its own file format, locking rules, and recovery logic.

## Core purposes

1. **Persistence:** Keep information when an application restarts.
2. **Efficient access:** Find records by keys, filters, and indexes.
3. **Consistency:** Apply rules so invalid data is less likely to be stored.
4. **Concurrency:** Coordinate simultaneous reads and updates.
5. **Security:** Authenticate users and limit access through privileges.
6. **Recovery:** Use backups and logs to restore after failure.
7. **Sharing:** Let authorized applications work with a common source of truth.

## Example: course enrollment

A school application can store students, courses, and enrollments. A foreign key can ensure an enrollment refers to an existing student and course. A transaction can create an enrollment and update a seat count together, so one part is not committed while the other fails.

## Data lifecycle

| Stage | Example activity | Useful control |
|---|---|---|
| Create | Register a new student | Validation and constraints |
| Use | Show a student's course list | Access permissions |
| Maintain | Correct a student's email | Audit trail where required |
| Retain | Keep records for a defined period | Retention policy |
| Dispose | Remove expired records | Verified deletion process |

## Database versus a plain file

A plain file can be appropriate for a small configuration or a static document. A database is generally more suitable when an application needs multiple concurrent users, structured queries, relationships, transactions, or managed access. The choice depends on requirements; a database is not automatically necessary for every piece of data.

## Questions to ask before choosing

- How much data will be stored, and how quickly will it grow?
- Which reads and writes must be fast?
- What consistency guarantees are required?
- How many users or services access the data concurrently?
- What are the backup, privacy, and recovery requirements?
- What skills and operating budget are available?

## Takeaway

The purpose of a database is not merely to hold bytes. It is to make information safely and predictably usable throughout an application's lifecycle.
