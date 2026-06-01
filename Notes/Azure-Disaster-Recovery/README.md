# 🔄 Azure Disaster Recovery

## What is Disaster Recovery (DR)?

**In simple words:** DR is your plan for when things go really wrong – a data center goes down, data gets corrupted, or a major outage happens. It's about **getting back to normal as fast as possible**.

> 💡 **DR = Your insurance policy.** You hope you never need it, but when disaster strikes, it saves your business.

---

## Key DR Concepts

### RTO and RPO

| Concept | Full Form | Meaning | Example |
|---------|-----------|---------|---------|
| **RTO** | Recovery Time Objective | How long until you're **back online** | "We need to be up within 4 hours" |
| **RPO** | Recovery Point Objective | How much **data loss** is acceptable | "We can afford to lose max 1 hour of data" |

```
Timeline:
... Data ... Data ... Data ... [DISASTER] ... ... ... [RECOVERED]
                         ↑                              ↑
                    Last backup                    Back online
                    ←── RPO ──→                    ←── RTO ──→
              (how much data lost)            (how long to recover)
```

> 💡 **Lower RTO and RPO = More expensive** (requires more redundancy and frequent backups).

---

## Azure Backup

### What is Azure Backup?

A **fully managed backup service** that backs up your data to Azure Recovery Services Vault.

> 💡 **Azure Backup = An automatic safety copy** of your important resources.

### What Can You Back Up?

| Resource | Backup Agent |
|----------|-------------|
| Azure VMs | Azure VM backup (agentless) |
| SQL in Azure VM | SQL Server backup |
| Azure Files | File share backup |
| Azure Blobs | Blob backup |
| Azure Disks | Disk backup |
| On-prem servers | MARS agent |
| On-prem VMware/Hyper-V | Azure Backup Server (MABS) |
| Azure Database for PostgreSQL | PostgreSQL backup |

### Recovery Services Vault

A **central place** that stores all your backup data.

```
Recovery Services Vault
├── VM Backups
│   ├── prod-web-vm (daily at 2 AM, keep 30 days)
│   └── prod-db-vm (daily at 1 AM, keep 90 days)
├── SQL Backups
│   └── prod-sql-db (every 15 min, keep 35 days)
└── File Share Backups
    └── shared-files (daily at 3 AM, keep 14 days)
```

### Backup Policy

Define **when** and **how long** to keep backups:

| Setting | Options |
|---------|---------|
| **Frequency** | Daily, weekly, monthly, yearly |
| **Time** | Specific time of day |
| **Instant restore** | Keep snapshot for 1-5 days (fast recovery) |
| **Daily retention** | 7-9999 days |
| **Weekly retention** | 1-5163 weeks |
| **Monthly retention** | 1-1188 months |
| **Yearly retention** | 1-99 years |

### Backup Types

| Type | How It Works | Speed |
|------|-------------|-------|
| **Full** | Complete copy of all data | Slowest, most storage |
| **Incremental** | Only changes since last backup | Fast, less storage |
| **Snapshot** | Point-in-time image | Instant, used for quick restore |

> Azure VM backup uses **incremental snapshots** by default.

---

## Azure Site Recovery (ASR)

### What is ASR?

A **disaster recovery service** that replicates VMs from one region to another. If your primary region goes down, you **failover** to the secondary region.

> 💡 **ASR = A clone of your entire environment in another region**, ready to take over when disaster strikes.

### How ASR Works

```
Primary Region (East US)              Secondary Region (West US)
┌─────────────────────┐              ┌─────────────────────┐
│  VM1 (running)      │  ──replicate──→  VM1 (standby)     │
│  VM2 (running)      │  ──replicate──→  VM2 (standby)     │
│  VM3 (running)      │  ──replicate──→  VM3 (standby)     │
└─────────────────────┘              └─────────────────────┘

         ↓ DISASTER!                      ↓ FAILOVER!
   Primary goes down              Secondary becomes primary
```

### ASR Key Features

| Feature | Description |
|---------|-------------|
| **Continuous replication** | Near-real-time data replication |
| **Recovery plans** | Automate failover sequence |
| **Test failover** | Test DR without impacting production |
| **Automatic failback** | Return to primary when it recovers |
| **Multi-VM consistency** | Fail over multiple VMs together |
| **Customizable** | Pre/post scripts during failover |

### ASR Scenarios

| Source | Target |
|--------|--------|
| Azure VM → Azure (another region) | Most common DR scenario |
| VMware → Azure | On-prem VMware DR to cloud |
| Hyper-V → Azure | On-prem Hyper-V DR to cloud |
| Physical server → Azure | Bare-metal server DR to cloud |

### Recovery Plans

Orchestrate failover with **ordered groups**:

```
Recovery Plan: "Production Failover"
├── Group 1: Database VMs (fail over first)
│   ├── Pre-action: Script to check replication
│   └── VMs: sql-primary, sql-secondary
├── Group 2: Application VMs
│   └── VMs: app-server-1, app-server-2
├── Group 3: Web VMs (fail over last)
│   └── VMs: web-server-1, web-server-2
└── Post-action: Update DNS records
```

---

## Database DR Options

### Azure SQL Database

| Feature | How It Works |
|---------|-------------|
| **Geo-replication** | Async replica in another region (up to 4 secondaries) |
| **Auto-failover groups** | Automatic failover with single connection endpoint |
| **Point-in-time restore** | Restore to any second within retention period |
| **Long-term backup retention** | Keep backups for years |

### Cosmos DB

| Feature | How It Works |
|---------|-------------|
| **Multi-region writes** | Write to any region (active-active) |
| **Automatic failover** | Fails over to another region automatically |
| **99.999% SLA** | With multi-region, achieves 5-nines availability |

---

## Storage DR Options

| Feature | How It Works |
|---------|-------------|
| **GRS/RA-GRS** | Geo-replicate data to paired region |
| **GZRS/RA-GZRS** | Zone + geo redundancy |
| **Failover** | Manually trigger storage account failover |
| **Blob versioning** | Keep previous versions of blobs |
| **Soft delete** | Recover deleted blobs within retention period |

---

## DR Strategies

| Strategy | RTO | RPO | Cost | Example |
|----------|-----|-----|------|---------|
| **Backup & Restore** | Hours to days | Hours | $ | Restore from backup |
| **Pilot Light** | 10-30 min | Minutes | $$ | Minimal standby (DB only) |
| **Warm Standby** | Minutes | Near-zero | $$$ | Scaled-down replica running |
| **Hot Standby / Active-Active** | Seconds | Zero | $$$$ | Full replica in another region |

```
Cost →→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→→

Backup/Restore     Pilot Light     Warm Standby     Hot Standby
    $                  $$              $$$              $$$$
  Hours              Minutes         Minutes          Seconds
(cheapest)                                          (most expensive)
```

---

## Availability Zones (for HA, not DR)

| Feature | Purpose |
|---------|---------|
| Zone-redundant deployment | Survive single zone failure (within a region) |
| Zone-redundant storage (ZRS) | Data replicated across zones |
| Zone-redundant Load Balancer | Distribute across zones |

> ⚠️ **HA ≠ DR**
> - **HA (High Availability)** = Survive individual failures (zone, rack)
> - **DR (Disaster Recovery)** = Survive entire region failures

---

## Azure Front Door for DR

- **Global load balancing** across regions
- **Health probes** detect region failures
- **Automatic failover** to healthy regions
- Use case: Multi-region web apps

```
Users → Azure Front Door → [Region 1: Healthy ✅] → Serve traffic
                          → [Region 2: Standby]
                          
Region 1 goes down:
Users → Azure Front Door → [Region 1: Down ❌]
                          → [Region 2: Active ✅] → Serve traffic
```

---

## Best Practices

1. ✅ Define **RTO and RPO** for every critical application
2. ✅ Use **Azure Backup** for all production resources
3. ✅ Deploy **ASR** for mission-critical VMs
4. ✅ Use **geo-replication** for databases
5. ✅ Conduct **DR drills** regularly (test failover)
6. ✅ Use **Recovery Plans** to automate failover sequence
7. ✅ Use **Traffic Manager or Front Door** for multi-region failover
8. ✅ Document your **DR runbook** (step-by-step recovery process)
9. ✅ Use **RA-GRS** for storage that needs read access during outages
10. ✅ Monitor **replication health** with alerts

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| RTO | How long until you're back online |
| RPO | How much data loss is acceptable |
| Azure Backup | Managed backup service for Azure resources |
| ASR | Replicates VMs to another region for DR |
| Geo-replication | Database replication across regions |
| Recovery Plan | Automated, ordered failover sequence |
| GRS/RA-GRS | Storage geo-redundancy to paired region |
| Pilot Light | Minimal standby (cheapest DR option with low RTO) |
