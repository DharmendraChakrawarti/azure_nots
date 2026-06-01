# 🏗️ Azure System Design Interview Q&A

### Q1: Design a highly available e-commerce platform on Azure.
**A:**

**Architecture:**
```
Users → Azure Front Door (CDN + WAF + global routing)
  ↓
Region 1 (Primary - East US)         Region 2 (DR - West US)
├── App Gateway + WAF                 ├── App Gateway + WAF
├── App Service (auto-scale)          ├── App Service (standby)
├── Azure Redis Cache                 ├── Azure Redis Cache
├── Azure SQL (auto-failover group)   ├── Azure SQL (geo-replica)
├── Blob Storage (RA-GRS)             ├── Blob Storage (read)
├── Service Bus (order queue)         │
├── Azure Functions (order processor) │
├── Azure Search (product search)     │
└── Key Vault (secrets)               └── Key Vault (secrets)

Monitoring: Application Insights + Azure Monitor + Sentinel
CI/CD: Azure DevOps Pipelines
IaC: Terraform
```

**Key decisions:**
- **Front Door** for global load balancing and DDoS protection
- **Redis Cache** for product catalog and session storage
- **Service Bus** for async order processing (prevents data loss)
- **SQL auto-failover group** for database DR
- **RA-GRS** storage for product images with CDN

---

### Q2: Design a real-time chat application for 1 million concurrent users.
**A:**

```
Mobile/Web Clients ↔ Azure SignalR Service (WebSocket connections)
                          ↑
                    App Service / AKS (business logic)
                          ↑
                    Azure Cosmos DB (chat history - global distribution)
                    Azure Redis Cache (online status, typing indicators)
                    Azure Blob Storage (file/image attachments)
                    Azure Notification Hubs (push notifications)
```

**Key decisions:**
- **Azure SignalR Service:** Managed WebSocket service, scales to millions
- **Cosmos DB:** Low latency globally, partition by chatRoomId
- **Redis:** Ephemeral data (online status, typing)
- **SignalR backplane** handles message distribution across instances

---

### Q3: Design a log aggregation and monitoring system for 100+ microservices.
**A:**

```
Microservices (AKS) → Application Insights SDK
                    → Container Insights (metrics/logs)
                    → Diagnostic settings
                          ↓
                    Log Analytics Workspace (centralized)
                          ↓
              ┌───────────┼───────────┐
              ↓           ↓           ↓
         Azure Monitor  Dashboards   Alerts → Action Groups
         Workbooks      Grafana      PagerDuty, Teams, Email
              ↓
         Microsoft Sentinel (security monitoring)
```

**Key decisions:**
- **Single Log Analytics Workspace** for centralized querying
- **Application Insights** per microservice with shared workspace
- **Structured logging** with correlation IDs for distributed tracing
- **KQL** queries for custom analysis
- **Workbooks** for operational dashboards

---

### Q4: Design a multi-tenant SaaS application on Azure.
**A:**

**Tenant isolation strategies:**

| Strategy | Isolation | Cost | Complexity |
|----------|-----------|------|-----------|
| **Shared everything** | Low | Lowest | Low |
| **Shared app, separate DB** | Medium | Medium | Medium |
| **Separate app + DB** | High | Highest | High |

**Recommended architecture (shared app, separate DB):**
```
Tenant request → Azure Front Door → App Service (shared)
                                        ↓
                                   Tenant Router (middleware)
                                        ↓
                              ┌─────────┼─────────┐
                              ↓         ↓         ↓
                          Tenant A DB  Tenant B  Tenant C DB
                          (Elastic Pool for cost sharing)
```

**Key decisions:**
- **Azure SQL Elastic Pool** for database cost optimization
- **App Configuration** for tenant-specific settings
- **Row-level security** or schema separation for data isolation
- **Azure AD B2C** for tenant user management

---

### Q5: Design a data pipeline that processes 10TB of data daily.
**A:**

```
Data Sources                    Ingestion           Processing
─────────────                   ──────────          ──────────
SQL databases    ──┐         ┌─ Data Factory ──→ Databricks (ETL)
CSV/JSON files   ──┤─────→──├─ Event Hub    ──→ Stream Analytics (real-time)
APIs             ──┤         └─ IoT Hub     ──→
IoT devices      ──┘

                    Storage              Analytics
                    ───────              ─────────
                    Data Lake Storage    Synapse Analytics (SQL)
                    Gen2 (raw + curated) Power BI (dashboards)
                                         Azure ML (predictions)
```

**Key decisions:**
- **Medallion architecture:** Bronze (raw) → Silver (cleaned) → Gold (curated)
- **Data Factory** for orchestration and scheduling
- **Databricks** for complex transformations (Spark)
- **Delta Lake** format for ACID transactions on data lake
- **Data Lake Storage Gen2** for cost-effective storage with hierarchical namespace

---

### Q6: Design a CI/CD system for a team of 50 developers working on microservices.
**A:**

```
Developer → Git Push → Azure Repos (monorepo or multi-repo)
                          ↓
                    YAML Pipeline (per service)
                          ↓
Build:   Compile → Test → SAST scan → Build Docker image → Push to ACR
                          ↓
Deploy Dev:    Auto-deploy → Run integration tests
Deploy Staging: Auto-deploy → Run E2E tests → Performance tests
Deploy Prod:   Manual approval → Canary (10%) → Full rollout
                          ↓
Monitor: Application Insights → Auto-rollback on error spike
```

**Key decisions:**
- **Monorepo with path triggers** (only build changed services)
- **Template pipelines** for standardization
- **Environment approvals** for production
- **Feature flags** (Azure App Configuration) for safe releases
- **DORA metrics** tracking (deployment frequency, lead time, MTTR)

---

### Q7: Design a disaster recovery solution with RTO < 15 min and RPO < 5 min.
**A:**

```
Strategy: Warm Standby (Active-Passive)

Primary (East US)                    Secondary (West US)
├── Azure Front Door ──────────────→ (automatic failover)
├── App Service (3 instances)        ├── App Service (1 instance, scale on failover)
├── Azure SQL (auto-failover group)  ├── Azure SQL (async replica)
├── Redis Cache (Premium)            ├── Redis Cache (geo-replica)
├── Blob Storage (RA-GRS)            ├── Blob Storage (read-only)
└── Key Vault                        └── Key Vault (replicated)

Failover Process:
1. Front Door detects health probe failure (30 sec)
2. Traffic routes to secondary region (automatic)
3. SQL auto-failover group promotes secondary (< 5 min)
4. App Service scales up in secondary (2-5 min)
5. Total RTO: ~10-15 minutes
6. RPO: ~5 seconds (async replication lag)
```

**Testing:**
- Monthly **DR drills** with documented runbook
- Automated **test failover** via Azure Pipelines
- **Chaos engineering** (Azure Chaos Studio)

---

### Q8: Design a secure API platform serving 10,000 requests per second.
**A:**

```
Clients → Azure Front Door (DDoS protection, WAF)
  ↓
API Management (rate limiting, auth, caching, analytics)
  ↓
┌──────────────┬──────────────┬──────────────┐
│ User API     │ Product API  │ Order API    │
│ (App Service)│ (App Service)│ (Functions)  │
│              │              │              │
│ Azure SQL    │ Cosmos DB    │ Service Bus  │
│ Redis Cache  │ Redis Cache  │ → Functions  │
└──────────────┴──────────────┴──────────────┘

Security:
├── Azure AD / Azure AD B2C (OAuth 2.0 + JWT)
├── APIM policies (rate limiting, JWT validation)
├── Private Endpoints (backend services)
├── Managed Identities (service-to-service)
└── Key Vault (secrets)
```

**Key decisions:**
- **APIM** for centralized API management
- **Rate limiting** per subscription: 1000 req/min standard, 10000 req/min premium
- **Response caching** in APIM for read-heavy APIs
- **Private Endpoints** to prevent direct backend access
- **Auto-scaling** on App Service and Functions

---

### Q9: Design a global content delivery platform (like a streaming service).
**A:**

```
Content Upload → Blob Storage → Azure Media Services (encoding)
                                     ↓
                              CDN Profile (Azure CDN / Front Door)
                              ├── POP in North America
                              ├── POP in Europe
                              ├── POP in Asia
                              └── POP in Australia

User Request → Nearest CDN POP → Cache hit? → Serve immediately
                                → Cache miss → Fetch from origin → Cache → Serve

Authentication: Azure AD B2C (user accounts)
Analytics: Event Hub → Stream Analytics → Cosmos DB → Power BI
```

**Key decisions:**
- **Azure CDN** with Premium tier for global coverage
- **Azure Media Services** for video encoding (multiple qualities)
- **Adaptive streaming** (HLS/DASH) for different bandwidths
- **Token authentication** on CDN to prevent unauthorized access
- **Geo-filtering** for content licensing restrictions

---

### Q10: Design an event-driven order processing system.
**A:**

```
Customer places order
  ↓
API (App Service) → Service Bus Topic
                         ↓
              ┌──────────┼──────────┬──────────┐
              ↓          ↓          ↓          ↓
         Subscription 1  Sub 2     Sub 3     Sub 4
         Order Service   Payment   Inventory  Notification
         (Function)      (Function) (Function) (Function)
              ↓          ↓          ↓          ↓
         Cosmos DB    Payment GW   SQL DB    Email/SMS
         (order store) (Stripe)    (stock)   (SendGrid)

Saga Pattern for distributed transactions:
  Order Created → Payment Charged → Inventory Reserved → Order Confirmed
                                      ↓ (if fails)
                               Payment Refunded → Order Cancelled

Dead-letter queue → Azure Function → Alert team + retry logic
```

**Key decisions:**
- **Service Bus Topics** for publish-subscribe (one event, many handlers)
- **Saga pattern** for distributed transactions (no 2-phase commit)
- **Dead-letter queue** for failed messages (investigation + retry)
- **Cosmos DB** for order store (global distribution, low latency)
- **Idempotent handlers** (process same message twice safely)
