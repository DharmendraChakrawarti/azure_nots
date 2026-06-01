# 🏢 Azure Architecture

## What is Azure Architecture?

**In simple words:** Architecture is about **designing your cloud setup** so it's reliable, secure, performant, cost-effective, and maintainable.

> 💡 **Good architecture = Building a strong foundation.** Get it right, and everything runs smoothly. Get it wrong, and you'll keep firefighting.

---

## Azure Well-Architected Framework (WAF)

Microsoft's guide to building excellent cloud solutions, based on **5 pillars**:

### The 5 Pillars

| Pillar | Focus | Question It Answers |
|--------|-------|-------------------|
| **Reliability** | Resiliency & recovery | "Will it keep running during failures?" |
| **Security** | Protect data & systems | "Is it safe from threats?" |
| **Cost Optimization** | Manage spending | "Are we wasting money?" |
| **Operational Excellence** | Operations & monitoring | "Can we manage it effectively?" |
| **Performance Efficiency** | Scalability & speed | "Will it handle the load?" |

---

### Pillar 1: Reliability

> "The ability of a system to recover from failures and continue to function."

| Practice | Example |
|----------|---------|
| Use Availability Zones | Deploy across 3 zones for 99.99% SLA |
| Design for failure | Assume things will fail, plan for it |
| Use auto-scaling | Handle traffic spikes automatically |
| Implement health probes | Detect unhealthy instances |
| Data redundancy | GRS/RA-GRS for storage |
| DR strategy | ASR, geo-replication, multi-region |

### Pillar 2: Security

> "Protect your application and data from threats."

| Practice | Example |
|----------|---------|
| Identity-first security | Azure AD, MFA, Conditional Access |
| Network segmentation | VNets, NSGs, Azure Firewall |
| Encrypt everything | At rest (AES-256) and in transit (TLS) |
| Least privilege | RBAC with minimal permissions |
| Protect secrets | Azure Key Vault |
| Monitor threats | Defender for Cloud, Sentinel |

### Pillar 3: Cost Optimization

> "Manage costs to maximize the value delivered."

| Practice | Example |
|----------|---------|
| Right-size resources | Don't over-provision VMs |
| Use reserved instances | Save up to 72% for predictable loads |
| Shut down idle resources | Auto-shutdown dev VMs at night |
| Choose right tier | Use Standard instead of Premium if sufficient |
| Monitor spending | Budgets, Cost Analysis, Advisor |

### Pillar 4: Operational Excellence

> "Operations processes that keep a system running in production."

| Practice | Example |
|----------|---------|
| Infrastructure as Code | Terraform, Bicep, ARM templates |
| Automate deployments | CI/CD with Azure Pipelines |
| Monitor everything | Azure Monitor, Log Analytics, App Insights |
| Incident management | Alerts, runbooks, on-call |
| Documentation | Architecture diagrams, runbooks |

### Pillar 5: Performance Efficiency

> "The ability of your system to adapt to changes in load."

| Practice | Example |
|----------|---------|
| Scale out instead of up | Use VMSS, multiple instances |
| Use caching | Azure Redis Cache, CDN |
| Choose right data store | SQL for relational, Cosmos for NoSQL |
| Optimize queries | Indexing, query plans |
| Use CDN | Azure CDN for static content |
| Load balancing | Distribute traffic across instances |

---

## Common Architecture Patterns

### 1. N-Tier Architecture

Traditional layered approach:

```
┌─────────────────────────────┐
│      Presentation Layer      │  → App Service / Static Web App
├─────────────────────────────┤
│      Business Logic Layer    │  → App Service / Functions
├─────────────────────────────┤
│        Data Layer            │  → Azure SQL / Cosmos DB
└─────────────────────────────┘
```

### 2. Microservices Architecture

Break your app into small, independent services:

```
┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
│User  │  │Order │  │Payment│  │Notif.│
│Svc   │  │Svc   │  │Svc    │  │Svc   │
└──┬───┘  └──┬───┘  └──┬────┘  └──┬───┘
   │         │         │          │
   └─────────┴─────────┴──────────┘
              Service Bus / Event Grid
```

- Each service has its **own database**
- Deploy independently
- Scale independently
- Host on **AKS** or **App Service**

### 3. Event-Driven Architecture

React to events instead of polling:

```
Event Sources → Event Grid/Hub → Event Handlers
  (Blob upload)                    (Azure Function)
  (DB change)                      (Logic App)
  (IoT message)                    (Stream Analytics)
```

### 4. CQRS (Command Query Responsibility Segregation)

Separate **read** and **write** operations:

```
Commands (Write)  →  Write DB (SQL)
                          ↓ (sync events)
Queries (Read)    ←  Read DB (Cosmos/Redis)
```

### 5. Hub-Spoke Network Topology

Centralized networking architecture:

```
                    ┌──────────────┐
                    │   Hub VNet    │
                    │  (Firewall,   │
                    │   VPN, DNS)   │
                    └──────┬───────┘
              ┌────────────┼────────────┐
              │            │            │
        ┌─────┴───┐  ┌────┴────┐  ┌───┴──────┐
        │Spoke 1  │  │Spoke 2  │  │Spoke 3   │
        │(Web App)│  │(API App)│  │(Database) │
        └─────────┘  └─────────┘  └──────────┘
```

- **Hub** = Shared services (firewall, VPN gateway, DNS)
- **Spoke** = Individual workloads
- Spokes communicate through the hub

---

## Multi-Region Architecture

For global apps and disaster recovery:

```
                    Azure Front Door / Traffic Manager
                    ┌────────────┬────────────┐
                    │            │            │
              ┌─────┴───┐  ┌───┴─────┐  ┌──┴──────┐
              │Region 1  │  │Region 2  │  │Region 3  │
              │(Primary) │  │(Secondary│  │(DR)      │
              │East US   │  │West US   │  │West EU   │
              └──────────┘  └─────────┘  └──────────┘
```

### Patterns

| Pattern | Description |
|---------|-------------|
| **Active-Passive** | One region active, one standby |
| **Active-Active** | Both regions serve traffic |
| **Active with read replica** | One writes, both read |

---

## Azure Landing Zone

### What is a Landing Zone?

A **pre-configured, best-practice environment** for hosting workloads in Azure.

> 💡 **Landing Zone = A ready-made runway** for your Azure journey. It sets up networking, identity, governance, and security properly from day one.

### Components

| Component | What It Sets Up |
|-----------|----------------|
| **Identity** | Azure AD, RBAC, PIM |
| **Network** | Hub-spoke VNet, firewall, DNS |
| **Governance** | Policies, management groups, tags |
| **Security** | Defender, Key Vault, logging |
| **Management** | Monitoring, backup, update management |

---

## Design Decision Framework

### Choosing Compute

```
Need full OS control?           → VM
Web app with no infra mgmt?     → App Service
Containerized microservices?    → AKS
Quick container job?            → ACI
Event-driven code?              → Azure Functions
Batch processing?               → Azure Batch
```

### Choosing Database

```
Relational + Microsoft stack?   → Azure SQL
Relational + open source?       → PostgreSQL / MySQL
Global NoSQL?                   → Cosmos DB
Key-value cache?                → Redis Cache
Time series?                    → Azure Data Explorer
Graph data?                     → Cosmos DB (Gremlin)
```

### Choosing Messaging

```
Reliable enterprise messaging?  → Service Bus
Big data event streaming?       → Event Hub
React to Azure events?          → Event Grid
Simple task queue?              → Storage Queue
```

---

## Best Practices

1. ✅ Follow the **Well-Architected Framework** for all designs
2. ✅ Use **Hub-Spoke** network topology for enterprise
3. ✅ Design for **failure** (assume everything can fail)
4. ✅ Use **PaaS** over IaaS when possible
5. ✅ Implement **multi-region** for critical applications
6. ✅ Use **Infrastructure as Code** for all deployments
7. ✅ Apply **defense in depth** (multiple security layers)
8. ✅ Start with the **Azure Landing Zone** for new environments
9. ✅ Use **Azure Architecture Center** for reference architectures
10. ✅ Review with **Well-Architected Review** tool

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Well-Architected Framework | 5 pillars for excellent cloud design |
| N-Tier | Traditional layered architecture |
| Microservices | Small, independent, loosely-coupled services |
| Hub-Spoke | Centralized networking with shared services |
| Landing Zone | Pre-configured best-practice environment |
| Active-Passive | One region active, one standby for DR |
| Active-Active | Multiple regions serving traffic simultaneously |
| CQRS | Separate read and write operations |
