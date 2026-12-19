# Database Technology Stack

## Relational SQL and NoSQL

Relational databases organize data into related tables and commonly use SQL. NoSQL is a broad family that includes document, key-value, wide-column, and graph databases. It is not one single data model, and many products provide more than one interface or capability.

| Consideration | Relational SQL | NoSQL (varies by model and product) |
|---|---|---|
| Data model | Tables, rows, columns, relationships | Documents, key-value pairs, graphs, or wide columns |
| Schema | Often defined and enforced centrally | May be flexible or model-specific |
| Relationships | Joins and foreign keys are common | Often modeled around access patterns; capabilities vary |
| Transactions | Mature transaction support is common | Support and scope vary by system |
| Scaling | Vertical scaling and distributed options | Many products are designed for horizontal distribution |
| Typical fit | Structured records and multi-row consistency needs | Flexible records or workload-specific access patterns |
| Examples | MySQL, PostgreSQL, SQL Server | MongoDB, Redis, Cassandra, Neo4j |

Neither category is universally better. Selection depends on data shape, query patterns, consistency requirements, scale, team experience, and operational constraints.

## Choosing a technology

Ask:

- What data must be stored, and how does it relate?
- What are the most common reads and writes?
- Which operations must be atomic and strongly consistent?
- How much growth and geographic distribution are expected?
- What backup, compliance, and availability targets apply?
- Can the team operate the technology and diagnose failures?

Start with a simple design that meets requirements. Measure the workload before adopting distributed components or duplicating data.

## Example technology stack

| Layer | Possible choice | Responsibility |
|---|---|---|
| User interface | Web or mobile framework | Collect and present information |
| Application | Service framework | Business rules and authorization |
| Relational database | MySQL | Structured transactional records |
| Object storage | Cloud object store | Images and downloadable files |
| Cache | Redis or in-process cache | Selected short-lived or frequently read values |
| Observability | Metrics, logs, traces | Health and performance insight |

## Data modeling reminder

A system can use multiple storage technologies, but every additional system adds deployment, security, monitoring, backup, and consistency work. Choose each one for a clear requirement and define which system owns each record.

## Takeaway

Choose a database by matching its strengths to the application's actual data and workload, not by popularity or a single scalability claim.
