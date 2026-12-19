# Database Integration

## Where a database fits

A database is one part of a larger software system. Application services usually own validation, authentication, and business rules, then use a database to persist the resulting state. Other integrations may publish events, generate reports, or copy data to analytical platforms.

```mermaid
flowchart LR
    UI[Web or mobile UI] --> API[Application API]
    API --> DB[(Transactional database)]
    API --> Q[Message broker]
    Q --> W[Background workers]
    W --> DB
    DB --> ETL[Change capture or scheduled export]
    ETL --> WH[(Analytics warehouse)]
    API --> OBJ[(Object storage for files)]
```

## Integration patterns

- **Direct query:** The application reads and writes the database through a driver.
- **Background worker:** Longer tasks are processed asynchronously from a queue.
- **Change data capture (CDC):** A consumer reads database changes for downstream uses; ordering and replay behavior must be understood.
- **ETL/ELT:** Data is extracted and loaded or transformed for analytics and reporting.
- **API-based integration:** A service exposes approved operations rather than sharing database credentials with other systems.

## Consistency across systems

A transaction generally cannot atomically update a database and an unrelated message broker or external service. A common pattern is the **transactional outbox**: write the business change and an event record in one database transaction, then publish the event asynchronously. Consumers should be designed to handle retries and duplicate delivery safely.

## Integration checklist

- Define ownership and authoritative source for each data item.
- Use stable schemas or versioned API contracts.
- Secure service identities and credentials.
- Use retries with limits and backoff for transient errors.
- Make asynchronous consumers idempotent where possible.
- Monitor lag, failed events, and reconciliation results.
- Avoid giving external systems direct broad access to production tables.

## Takeaway

Integration is about coordinating data ownership and failure behavior, not simply making two services connect.
