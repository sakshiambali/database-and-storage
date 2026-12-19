# Introduction to Database and Storage

## What is data?

Data is a recorded fact or observation. Examples include a student's name, an order total, a sensor reading, or a photo. By itself, a value may have little meaning; structure and context make it useful.

## What is a database?

A database is an organized collection of data that can be stored, searched, changed, and protected. A database management system (DBMS) is the software that manages that collection and provides controlled access to it. MySQL, PostgreSQL, MongoDB, and SQLite are examples of database systems.

## What is storage?

Storage is the medium or service that retains data, such as a disk, solid-state drive, network volume, or cloud object store. A DBMS uses storage but adds structures and behavior such as tables, indexes, transactions, permissions, and query processing.

| Term | Meaning | Example |
|---|---|---|
| Data | Recorded facts | `student_name = "Amina"` |
| Database | Organized, addressable data | A school database |
| DBMS | Software that manages and queries data | MySQL Server |
| Storage | Persistent medium for bytes | SSD or cloud object storage |

## Why the distinction matters

An application often uses more than one storage type. It may keep payment and order records in a relational database, images in object storage, and frequently requested values in a cache. Each system is chosen for the access pattern and reliability requirements.

## Key terms

- **Schema:** The defined structure of data, such as tables and columns.
- **Query:** A request to read or change data.
- **Transaction:** A group of operations treated as one logical unit.
- **Backup:** A separate copy used to restore data after loss or corruption.
- **Availability:** The ability of a service to be accessed when needed.

## A simple example

A school application stores student records. A user interface sends a request to an application service. The service validates the request and asks a database to save or retrieve the record. The result is returned to the user interface.

## Takeaway

Databases are managed systems for organizing and working with data; storage is the underlying persistence medium or service. Understanding both helps teams make sound choices about correctness, cost, and growth.
