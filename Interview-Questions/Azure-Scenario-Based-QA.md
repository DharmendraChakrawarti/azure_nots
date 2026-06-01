# 🎯 Azure Scenario-Based Interview Q&A

### Q1: Your company wants to migrate 50 on-prem VMs to Azure. How would you approach this?
**A:**
1. **Assess:** Use Azure Migrate to discover and assess on-prem VMs (compatibility, sizing, costs)
2. **Plan:** Group VMs by application, define migration order (DB first, then app, then web)
3. **Network:** Set up VPN/ExpressRoute for hybrid connectivity, design Azure VNet
4. **Migrate:** Use Azure Migrate (agentless or agent-based replication) for lift-and-shift
5. **Test:** Run test failover, validate applications work
6. **Cutover:** Switch DNS/traffic to Azure, decommission on-prem
7. **Optimize:** Right-size VMs, enable backup, monitoring, and governance

---

### Q2: A production VM is running at 95% CPU consistently. How do you handle this?
**A:**
1. **Investigate:** Check Azure Monitor metrics – is it genuine load or a runaway process?
2. **Short term:** Scale **up** (increase VM size) for immediate relief
3. **Long term:** Scale **out** using VMSS with auto-scaling rules
4. **Optimize:** Profile the application – fix inefficient code/queries
5. **Consider:** Move to App Service or AKS if workload suits PaaS
6. **Monitor:** Set up alerts for CPU > 80% to catch issues early

---

### Q3: Your app needs to handle 10x traffic during Black Friday sales. How do you prepare?
**A:**
1. Use **VMSS** or **App Service auto-scale** with scale-out rules
2. Add **Azure Redis Cache** to reduce database load
3. Use **Azure CDN** for static content
4. **Load test** beforehand with Azure Load Testing
5. Set up **Azure Front Door** for global distribution
6. Pre-scale **database** (increase DTUs or RU/s for Cosmos DB)
7. Use **Queue/Service Bus** to handle order spikes asynchronously
8. Monitor with **Application Insights** (alerts for response time, errors)

---

### Q4: A developer accidentally deleted a production database. How do you recover?
**A:**
1. **Azure SQL:** Use **point-in-time restore** (any second within retention period, 7-35 days)
2. **Cosmos DB:** Use **continuous backup** with point-in-time restore
3. **Azure Backup:** Restore from Recovery Services Vault
4. **Prevention:** 
   - Enable **resource locks** (CanNotDelete) on production resources
   - Use **RBAC** to restrict delete permissions
   - Enable **soft delete** where available

---

### Q5: Your company wants two apps to communicate asynchronously. What do you recommend?
**A:** Depends on the use case:
- **Simple task queue:** Azure Storage Queue (cheapest, simplest)
- **Reliable enterprise messaging:** Azure Service Bus (guaranteed delivery, dead-letter, transactions)
- **Event streaming (millions/sec):** Azure Event Hub (telemetry, IoT)
- **React to events:** Azure Event Grid (lightweight pub/sub)

For most business applications, I'd recommend **Azure Service Bus** for reliability.

---

### Q6: Your team deploys infrastructure manually via the Azure Portal. How would you improve this?
**A:**
1. **Adopt IaC:** Implement Terraform or Bicep for all infrastructure
2. **Version control:** Store IaC code in Azure Repos/GitHub
3. **CI/CD:** Create Azure Pipelines for automated deployment
4. **Environments:** Use separate pipelines for dev/staging/prod with approvals
5. **Governance:** Use Azure Policy to prevent manual changes
6. **Audit:** Enable Activity Log forwarding to Log Analytics

---

### Q7: An application needs to store and retrieve images uploaded by users. Design the solution.
**A:**
```
User → App Service / Functions → Azure Blob Storage (Hot tier)
                                        ↓
                                 CDN (cache images globally)
                                        ↓
                                 Lifecycle policy (move old images to Cool/Archive)
```
- Use **Blob Storage** for image storage (cheap, scalable)
- **CDN** for fast global delivery
- **Managed Identity** for authentication (no storage keys)
- **Private Endpoint** for secure access
- **Lifecycle management** to auto-tier old images
- **Soft delete + versioning** for accidental deletion protection

---

### Q8: You need to connect 3 branch offices to Azure. What do you recommend?
**A:**
- **Small offices (< 1 Gbps):** Site-to-Site **VPN** (encrypted tunnel over internet)
- **Main office (high bandwidth, low latency):** **ExpressRoute** (dedicated connection)
- **Architecture:** Use **Azure Virtual WAN** to connect all sites through a central hub
- **Network topology:** Hub-Spoke with shared services in the hub
- **Backup connectivity:** Use VPN as backup for ExpressRoute

---

### Q9: Your application has intermittent connection failures to Azure SQL Database. How do you troubleshoot?
**A:**
1. Check **Azure Service Health** for SQL outages
2. Review **Resource Health** for your specific SQL instance
3. Check **connection pool exhaustion** (too many open connections)
4. Enable **Azure SQL Diagnostics** for detailed error logging
5. Verify **firewall rules** and **Private Endpoint** configuration
6. Check for **DTU/vCore throttling** (resource limits hit)
7. Implement **retry logic** with exponential backoff in app code
8. Use **Connection Monitor** in Network Watcher

---

### Q10: Design a CI/CD pipeline for a microservices application on AKS.
**A:**
```
Developer pushes code → Azure Repos trigger
  ↓
Build Stage:
  - Run unit tests
  - Build Docker image
  - Push to ACR
  - Run security scan (Defender for Containers)
  ↓
Deploy to Dev (auto):
  - Helm upgrade to dev AKS namespace
  - Run integration tests
  ↓
Deploy to Staging (auto):
  - Helm upgrade to staging namespace
  - Run E2E tests
  ↓
Deploy to Production (manual approval):
  - Helm upgrade with canary/rolling strategy
  - Monitor Application Insights for errors
  - Automatic rollback if error rate spikes
```

---

### Q11: Your monthly Azure bill increased by 40% unexpectedly. How do you investigate?
**A:**
1. Open **Cost Management → Cost Analysis**
2. Filter by **date range** to find when the spike started
3. Group by **Resource** to find the top cost drivers
4. Group by **Service Name** and **Location** for patterns
5. Check for **orphaned resources** (unused disks, IPs, NICs)
6. Check for **unintentionally running** dev/test resources
7. Verify **auto-scaling** isn't over-provisioning
8. Set up **budgets with alerts** to prevent future surprises
9. Review **Azure Advisor** cost recommendations

---

### Q12: Your app needs to process 1 million events per second from IoT devices. Design the solution.
**A:**
```
IoT Devices → IoT Hub / Event Hub (ingest millions/sec)
  ↓
Stream Analytics (real-time processing, anomaly detection)
  ↓
├── Hot path: Cosmos DB → Real-time dashboard (Power BI)
├── Warm path: Azure SQL → Business reporting
└── Cold path: Data Lake Storage → Batch analytics (Databricks)
```
- **Event Hub** for high-throughput ingestion
- **Stream Analytics** for real-time processing
- **Cosmos DB** for low-latency queries
- **Data Lake** for historical analytics
