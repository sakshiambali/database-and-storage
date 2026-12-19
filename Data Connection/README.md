# Connecting an Application to a Database

## Connection flow

An application typically uses a vendor-supported driver or connector. It opens a network connection or local socket, authenticates with a database account, submits parameterized queries, handles results, and releases the connection.

```mermaid
sequenceDiagram
    participant App as Application
    participant Pool as Connection pool
    participant DB as Database
    App->>Pool: Request connection
    Pool->>DB: Open or reuse authenticated connection
    App->>DB: Execute parameterized query
    DB-->>App: Rows or status / error
    App->>Pool: Return connection
```

## Connection practices

1. Use a supported driver and compatible database version.
2. Keep credentials in a secrets manager or protected environment configuration, not in source control.
3. Use a database account with only the permissions the application needs.
4. Use connection pooling for services that make frequent requests; configure pool size and timeouts deliberately.
5. Parameterize query values rather than concatenating user input into SQL.
6. Set connection and query timeouts and handle failures explicitly.
7. Use encrypted connections when required by the network and security design.

## Parameterized query example

The following is conceptual Python DB-API style; placeholder syntax varies by driver:

```python
cursor.execute(
    "SELECT student_id, full_name FROM students WHERE student_id = %s",
    (student_id,),
)
```

Parameters separate data values from SQL structure and help prevent SQL injection. Table names and sort directions usually cannot be bound as values; if they must vary, select them from a strict allowlist.

## Connection string example

A generic format is:

```text
mysql://<user>:<password>@<host>:3306/<database>
```

Do not commit a real connection string containing credentials. Store secrets outside the repository and rotate exposed credentials.

## Common connection problems

| Symptom | Possible cause | First checks |
|---|---|---|
| Authentication rejected | Incorrect secret or insufficient privileges | Account, host restrictions, grants |
| Connection timeout | Network route, firewall, server availability | DNS, port, server health, network policy |
| Too many connections | Pool leak or excessive pool size | Pool metrics, connection cleanup, DB limits |
| Slow requests | Expensive query or lock contention | Query plan, indexes, wait/lock metrics |

## Takeaway

Reliable connectivity depends on more than a host and password. Secure credentials, least privilege, parameterization, pooling, timeouts, and clear error handling are all part of the connection design.
