# 🗄️ Azure Databases

## What is Azure Database Service?

**In simple words:** Azure offers **managed database services** where Microsoft handles backups, patching, high availability, and scaling – you just focus on your data.

> 💡 **Managed = Azure takes care of the hard stuff** (patching, backups, failover). You just use the database.

---

## Azure SQL Database

### What is Azure SQL?

A **fully managed relational database** service based on Microsoft SQL Server.

### Deployment Options

| Option | What It Is | Use Case |
|--------|-----------|----------|
| **Single Database** | One isolated database | Simple apps, microservices |
| **Elastic Pool** | Multiple databases sharing resources | SaaS apps with multiple tenants |
| **SQL Managed Instance** | Near-100% SQL Server compatibility | Lift-and-shift from on-prem SQL Server |
| **SQL Server on VM** | Full SQL Server on an Azure VM (IaaS) | Need full OS-level control |

### Purchasing Models

| Model | How It Works | Best For |
|-------|-------------|----------|
| **DTU (Database Transaction Unit)** | Bundled CPU + IO + Memory | Simple, predictable workloads |
| **vCore** | Choose CPU cores, memory, storage separately | Flexible, large workloads |
| **Serverless** | Auto-scales, auto-pauses when idle | Dev/test, variable workloads |

### Key Features

- **Automatic backups** (7-35 day retention)
- **Geo-replication** for disaster recovery
- **Automatic tuning** (index recommendations)
- **Advanced Threat Protection** (detects anomalies)
- **Elastic Query** (query across databases)
- **Transparent Data Encryption (TDE)** – always on

---

## Azure Cosmos DB

### What is Cosmos DB?

A **globally distributed, multi-model NoSQL database** designed for massive scale and low latency.

> 💡 **Cosmos DB = A database that works anywhere in the world with millisecond response times.**

### Key Features

- **Global distribution** – replicate data to any Azure region
- **Single-digit millisecond latency** (guaranteed by SLA)
- **99.999% availability SLA** (5 nines!)
- **Multi-model** – supports multiple data models/APIs

### Supported APIs

| API | Data Model | Use Case |
|-----|-----------|----------|
| **NoSQL** (native) | JSON documents | Web/mobile apps, IoT |
| **MongoDB** | JSON documents | Apps already using MongoDB |
| **Cassandra** | Wide-column | High-throughput writes |
| **Table** | Key-value | Simple key-value lookups |
| **Gremlin** | Graph | Social networks, recommendations |
| **PostgreSQL** | Relational | PostgreSQL workloads |

### Consistency Levels

Cosmos DB offers **5 consistency levels** (from strongest to weakest):

| Level | Meaning | Latency | Use Case |
|-------|---------|---------|----------|
| **Strong** | Everyone sees the same data instantly | Highest | Financial transactions |
| **Bounded Staleness** | Data may lag by X seconds or K operations | High | Leaderboards |
| **Session** | Consistent within a user session | Medium | Shopping cart (recommended default) |
| **Consistent Prefix** | Reads never see out-of-order writes | Low | Social feeds |
| **Eventual** | Data will eventually be consistent | Lowest | View counters |

### Cosmos DB Pricing

- Based on **Request Units (RU/s)** – a measure of throughput
- **Provisioned throughput:** Set RU/s, pay per hour
- **Serverless:** Pay per request (good for low/variable traffic)
- **Autoscale:** Automatically scale between min and max RU/s

---

## Azure Database for MySQL

- **Fully managed MySQL** database
- Supports MySQL 5.7 and 8.0
- **Flexible Server** (recommended) – better control over config
- Built-in HA, backups, and scaling
- Use case: PHP/WordPress apps, web apps using MySQL

---

## Azure Database for PostgreSQL

- **Fully managed PostgreSQL** database
- Deployment options:
  - **Flexible Server** (recommended) – single node or HA
  - **Cosmos DB for PostgreSQL** (formerly Hyperscale/Citus) – distributed PostgreSQL
- Supports PostgreSQL 13, 14, 15, 16
- Use case: Open-source apps, GIS (PostGIS), complex queries

---

## Azure Database for MariaDB

- **Fully managed MariaDB** database
- Based on MariaDB Community Edition
- Similar to MySQL but with some extra features
- ⚠️ **Being retired** – Microsoft recommends migrating to Azure Database for MySQL

---

## Azure Cache for Redis

### What is Redis Cache?

An **in-memory data store** for super-fast data access (sub-millisecond latency).

> 💡 **Redis = A super-fast scratchpad.** Store frequently accessed data here instead of querying the database every time.

### Use Cases

- **Caching** – store database query results
- **Session store** – store user sessions
- **Message broker** – pub/sub messaging
- **Leaderboards** – sorted sets for ranking

### Tiers

| Tier | Features |
|------|----------|
| **Basic** | Single node, no SLA (dev/test) |
| **Standard** | Primary/replica, 99.9% SLA |
| **Premium** | Clustering, persistence, VNet, geo-replication |
| **Enterprise** | Redis modules (RediSearch, RedisBloom, etc.) |

---

## Comparing Azure Database Services

| Service | Type | Best For |
|---------|------|----------|
| **Azure SQL** | Relational (SQL Server) | .NET/Microsoft stack apps |
| **Cosmos DB** | NoSQL (multi-model) | Global apps, massive scale |
| **MySQL** | Relational (MySQL) | Open-source apps, WordPress |
| **PostgreSQL** | Relational (PostgreSQL) | Complex queries, GIS |
| **Redis Cache** | In-memory cache | Fast caching, sessions |
| **SQL on VM** | Full SQL Server (IaaS) | Full control, legacy apps |

---

## Database Migration

### Azure Database Migration Service (DMS)

- **Managed service** to migrate databases to Azure
- Supports SQL Server → Azure SQL, MySQL → Azure MySQL, etc.
- **Online migration** – minimal downtime (keeps syncing until cutover)
- **Offline migration** – one-time migration (requires downtime)

### Migration Path Examples

```
On-prem SQL Server  →  Azure SQL Database (or Managed Instance)
On-prem MySQL       →  Azure Database for MySQL
On-prem PostgreSQL  →  Azure Database for PostgreSQL
On-prem MongoDB     →  Azure Cosmos DB (MongoDB API)
```

---

## Best Practices

1. ✅ Use **managed databases** instead of running DB on a VM (less operational burden)
2. ✅ Enable **geo-replication** for disaster recovery
3. ✅ Use **Azure Redis Cache** in front of your database for read-heavy workloads
4. ✅ Use **connection pooling** to avoid exhausting connections
5. ✅ Enable **Threat Detection** and **Auditing** on SQL databases
6. ✅ Use **Private Endpoints** to keep database traffic off the internet
7. ✅ Set up **automatic backups** and test restore procedures
8. ✅ Use **read replicas** to offload read traffic

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Azure SQL | Managed SQL Server database |
| Cosmos DB | Globally distributed NoSQL database |
| MySQL | Managed MySQL database |
| PostgreSQL | Managed PostgreSQL database |
| Redis Cache | In-memory cache for fast data access |
| DMS | Service to migrate databases to Azure |
