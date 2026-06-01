# 🏗️ Azure Architect (AZ-305) Interview Q&A

## Architecture Design

### Q1: What is the Azure Well-Architected Framework?
**A:** A set of **5 pillars** for building excellent cloud solutions:
1. **Reliability** – resiliency and recovery
2. **Security** – protect data and systems
3. **Cost Optimization** – manage spending
4. **Operational Excellence** – operations and monitoring
5. **Performance Efficiency** – scalability and speed

---

### Q2: When would you choose microservices over monolithic architecture?
**A:** Choose **microservices** when:
- Teams need to **deploy independently**
- Different components need **different scaling**
- You want to use **different technologies** per service
- The application is **complex with many domains**

Choose **monolithic** when:
- Simple application with a small team
- Quick to develop and deploy
- Less operational overhead needed

---

### Q3: How do you design a multi-region architecture?
**A:**
1. Use **Azure Front Door** or **Traffic Manager** for global routing
2. Deploy services in **2+ regions**
3. Use **Active-Passive** (cheaper) or **Active-Active** (better RTO)
4. **Geo-replicate** databases (Azure SQL auto-failover groups, Cosmos DB multi-region)
5. Use **RA-GRS** for storage
6. Define **RTO/RPO** requirements
7. Test failover regularly with **DR drills**

---

### Q4: How do you choose between Azure SQL, Cosmos DB, and PostgreSQL?
**A:**
| Choose | When |
|--------|------|
| **Azure SQL** | Relational data, .NET stack, existing SQL Server expertise |
| **Cosmos DB** | Global distribution, multi-model, <10ms latency, massive scale |
| **PostgreSQL** | Open-source stack, GIS data (PostGIS), complex queries |
| **MySQL** | PHP/WordPress apps, LAMP stack |
| **Redis** | Caching, session storage, real-time features |

---

### Q5: What is the Hub-Spoke network topology?
**A:** A networking pattern where:
- **Hub VNet:** Contains shared services (firewall, VPN, DNS, monitoring)
- **Spoke VNets:** Individual workloads peered to the hub
- All traffic flows through the hub for **centralized security**
- Spokes don't communicate directly (go through hub firewall)

---

### Q6: How do you design for high availability?
**A:**
1. Use **Availability Zones** (99.99% SLA)
2. Deploy **multiple instances** with load balancing
3. Use **auto-scaling** for demand changes
4. Implement **health probes** and automatic failover
5. Use **managed services** (PaaS) when possible
6. Eliminate **single points of failure**
7. Design with **graceful degradation** (partial function > total failure)

---

### Q7: When do you recommend PaaS over IaaS?
**A:** Recommend **PaaS** when:
- Team wants to **focus on code, not infrastructure**
- Built-in HA, scaling, and patching are valuable
- Total cost of ownership is lower

Recommend **IaaS** when:
- Need **full control** over OS and software
- Running **legacy applications** that can't be refactored
- Specific OS or software requirements exist

---

### Q8: How do you design a data pipeline in Azure?
**A:**
```
Data Sources → Ingestion → Processing → Storage → Analytics
```
- **Ingestion:** Event Hub, IoT Hub, Data Factory
- **Processing:** Databricks, Stream Analytics, Functions
- **Storage:** Data Lake Storage Gen2, Synapse
- **Analytics:** Synapse Analytics, Power BI
- **Orchestration:** Data Factory pipelines

---

### Q9: What is CQRS pattern and when would you use it?
**A:** Command Query Responsibility Segregation – separate **read** and **write** operations into different models/databases.
- **Write DB:** Optimized for writes (SQL, normalized)
- **Read DB:** Optimized for reads (denormalized, cached, Cosmos DB)
- Use when: Read and write patterns differ significantly, high read-to-write ratio, event sourcing

---

### Q10: How do you handle secrets management in architecture?
**A:**
1. Use **Azure Key Vault** for all secrets, keys, and certificates
2. Use **Managed Identities** (no secrets in code)
3. Never store secrets in app settings, code, or config files
4. Use **Key Vault References** in App Service/Functions
5. Enable **automatic rotation** for secrets
6. Use **RBAC** to control access to Key Vault

---

### Q11: Design an architecture for a global e-commerce application.
**A:**
```
Users → Azure Front Door (CDN + WAF + routing)
  → Region 1: App Service → Azure SQL (primary)
  → Region 2: App Service → Azure SQL (geo-replica)
  
Supporting services:
  - Azure Redis Cache (session, product catalog cache)
  - Azure Blob Storage (product images) + CDN
  - Azure Search (product search)
  - Service Bus (order processing queue)
  - Azure Functions (order notifications, inventory updates)
  - Key Vault (secrets)
  - Application Insights (monitoring)
```

---

### Q12: How do you decide between Azure Functions, App Service, and AKS?
**A:**
| Criteria | Functions | App Service | AKS |
|----------|-----------|-------------|-----|
| Workload | Event-driven, short tasks | Web apps, APIs | Microservices |
| Scaling | Auto (to zero) | Auto (min 1 instance) | Auto (complex) |
| State | Stateless | Stateful | Stateful |
| Complexity | Simple | Medium | High |
| Cost | Pay per execution | Per instance | Per node |
| Control | Least | Medium | Most |

---

### Q13: What is the Strangler Fig pattern?
**A:** A migration pattern to incrementally replace a **monolithic application** with microservices:
1. Put a **facade/gateway** in front of the monolith
2. Build new features as **microservices**
3. Gradually redirect traffic from monolith to microservices
4. Eventually, the monolith is fully replaced ("strangled")

---

### Q14: How do you design authentication for a multi-tier application?
**A:**
- **Frontend:** Azure AD / Azure AD B2C for user login (OAuth 2.0 / OpenID Connect)
- **API tier:** JWT token validation, API Management for rate limiting
- **Service-to-service:** Managed Identities (no credentials)
- **Database:** Managed Identity or Azure AD authentication
- Add **Conditional Access** for admin access

---

### Q15: How do you estimate costs for a new architecture?
**A:**
1. Use **Azure Pricing Calculator** for initial estimates
2. Consider: compute, storage, networking (egress), licenses
3. Factor in **Reserved Instances** for always-on resources
4. Account for **data transfer costs** (especially multi-region)
5. Add **20-30% buffer** for unexpected costs
6. Set up **budgets and alerts** from day one
7. Review with **Azure Advisor** regularly
