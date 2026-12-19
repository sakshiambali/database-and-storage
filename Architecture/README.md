# Database Architecture

## Common deployment pattern

Many applications use a client-server pattern: application services connect to a database server over a private network. The database server manages authentication, query processing, transactions, and persistence. In production, backups, monitoring, and recovery processes support the database but are not substitutes for sound application design.

```mermaid
flowchart LR
    U[Users] --> W[Web or mobile client]
    W --> API[Application service]
    API -->|Authenticated connection| DB[(Primary database)]
    DB --> VOL[(Persistent storage)]
    DB -->|Replication stream| R[(Read replica)]
    API -->|Read-only workload when appropriate| R
    DB --> B[Backup process]
    B --> OBJ[(Separate backup storage)]
    M[Monitoring and alerting] -. observes .-> DB
    M -. observes .-> API
```

## Main patterns

| Pattern | Description | Considerations |
|---|---|---|
| Embedded | Database runs inside or alongside one application, as with SQLite | Simple deployment; suited to local or modest single-node workloads |
| Client-server | Applications connect to a separate database service | Centralized access and administration; network and operations matter |
| Primary-replica | A primary accepts writes and replicas copy changes | Can help read scaling and availability; replication lag and failover require planning |
| Sharded | Data is partitioned across database nodes | Can scale selected workloads; adds routing and operational complexity |
| Managed service | A provider operates some infrastructure and maintenance | Reduces operational burden; does not remove responsibility for data design, access, and recovery |

## High availability and disaster recovery

High availability aims to restore service quickly after a component failure, often using redundancy and failover. Disaster recovery addresses larger outages and data loss through recoverable copies, documented procedures, and tested restoration. Teams should define recovery point objective (RPO: acceptable data loss) and recovery time objective (RTO: acceptable restoration time).

## Architecture decisions

- Keep database access behind trusted application services where practical.
- Isolate database network access and apply least privilege.
- Choose replication, partitioning, and backup strategies based on measured needs.
- Monitor latency, errors, capacity, replication health, and backup completion.
- Test restore and failover procedures; an untested backup is an assumption.

## Takeaway

Architecture is a set of trade-offs. A single well-managed database may be better than a distributed design until requirements and measured load justify additional complexity.
