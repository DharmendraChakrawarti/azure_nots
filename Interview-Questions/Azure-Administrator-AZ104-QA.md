# 🔧 Azure Administrator (AZ-104) Interview Q&A

## Identity & Governance

### Q1: How do you assign RBAC roles in Azure?
**A:** RBAC roles are assigned using three components:
1. **Security Principal** – who (user, group, service principal, managed identity)
2. **Role Definition** – what (Owner, Contributor, Reader, or custom role)
3. **Scope** – where (Management Group → Subscription → Resource Group → Resource)

Roles inherit downward. Assign at the highest scope needed, following least privilege.

---

### Q2: What is the difference between Owner, Contributor, and Reader roles?
**A:**
- **Owner:** Full access + can assign roles to others
- **Contributor:** Full access but cannot assign roles
- **Reader:** View-only (read access)
- **User Access Administrator:** Can only manage role assignments

---

### Q3: How do you create a custom RBAC role?
**A:** Define a JSON with `Actions` (allowed), `NotActions` (excluded), and `AssignableScopes`. Example:
```json
{
  "Name": "VM Operator",
  "Actions": ["Microsoft.Compute/virtualMachines/start/action",
               "Microsoft.Compute/virtualMachines/restart/action"],
  "AssignableScopes": ["/subscriptions/xxxx"]
}
```

---

### Q4: What is Azure Policy and how does it differ from RBAC?
**A:** 
- **RBAC** = Who can do what (user permissions)
- **Azure Policy** = What can be done (resource rules)
- Example: RBAC lets a user create VMs. Policy ensures VMs are only created in specific regions.

---

### Q5: How do Resource Locks work?
**A:**
- **CanNotDelete:** Allows read/modify but prevents deletion
- **ReadOnly:** Allows read only (no modify, no delete)
- Locks are inherited by child resources
- Even Owners can't bypass locks – must remove the lock first

---

## Storage

### Q6: What are the types of Azure Storage redundancy?
**A:**
| Type | Copies | Protection |
|------|--------|-----------|
| **LRS** | 3 in same data center | Hardware failure |
| **ZRS** | 3 across zones | Zone failure |
| **GRS** | 6 (3 local + 3 paired region) | Regional failure |
| **RA-GRS** | Same as GRS + read access to secondary | Regional failure + read |
| **GZRS** | 3 zones + 3 in paired region | Zone + regional failure |

---

### Q7: What is the difference between Blob access tiers?
**A:**
- **Hot:** Frequent access, highest storage cost, lowest access cost
- **Cool:** Infrequent access (30+ days), lower storage, higher access
- **Cold:** Rarely accessed (90+ days), even lower storage
- **Archive:** Offline storage (180+ days), cheapest storage, must rehydrate to access

---

### Q8: What are SAS tokens?
**A:** Shared Access Signatures are **temporary, limited-access tokens** for storage resources. Types:
- **Account SAS:** Access to storage services
- **Service SAS:** Access to specific service (blob, file)
- **User Delegation SAS:** Secured with Azure AD (most secure)

Always set expiry times and limit permissions to what's needed.

---

### Q9: How do you secure an Azure Storage account?
**A:**
1. Use **Private Endpoints** (no public access)
2. Enable **Firewall rules** (restrict to specific IPs/VNets)
3. Use **Azure AD** authentication instead of access keys
4. Store access keys in **Key Vault**
5. Use **SAS tokens** with short expiry for external access
6. Enable **soft delete** and **versioning**
7. Enforce **HTTPS only** and **minimum TLS 1.2**

---

### Q10: What is Azure File Sync?
**A:** A service that syncs **on-premises Windows file servers with Azure Files**. Provides local caching (fast access) with cloud storage (centralized). Supports **cloud tiering** – infrequently used files are replaced with pointers, freeing local disk space.

---

## Compute

### Q11: What is the difference between Availability Sets and Availability Zones?
**A:**
| Feature | Availability Set | Availability Zone |
|---------|-----------------|------------------|
| Protection | Rack/hardware failure | Data center failure |
| SLA | 99.95% | 99.99% |
| Scope | Same data center | Different data centers |
| Components | Fault Domains + Update Domains | Zone 1, 2, 3 |

---

### Q12: How does VMSS auto-scaling work?
**A:** VMSS auto-scaling uses **rules** based on metrics:
1. **Scale-out rule:** When CPU > 75% for 10 min → add 2 instances
2. **Scale-in rule:** When CPU < 25% for 10 min → remove 1 instance
3. Set **min/max** instance counts
4. Can also scale on schedule (e.g., more instances during business hours)

---

### Q13: What are deployment slots in App Service?
**A:** Deployment slots are **separate environments** within an App Service:
- Deploy new code to a **staging slot** (test it)
- **Swap** staging ↔ production with zero downtime
- If something goes wrong, **swap back** instantly
- Each slot has its own URL, config, and can have different settings

---

### Q14: How do you choose the right VM size?
**A:**
- **B-series:** Burstable, dev/test
- **D-series:** General purpose, business apps
- **E-series:** Memory-optimized, databases
- **F-series:** Compute-optimized, batch processing
- **N-series:** GPU, AI/ML
- Use **Azure Advisor** to right-size based on actual usage

---

### Q15: What is Azure Bastion and why should you use it?
**A:** Azure Bastion provides **secure RDP/SSH access** to VMs through the browser **without public IPs**. Benefits:
- VMs don't need public IP addresses
- No need to open port 3389/22 to the internet
- Connection over SSL in the Azure Portal
- Protects against port scanning attacks

---

## Networking

### Q16: What is VNet Peering and what are its limitations?
**A:** VNet Peering connects two VNets so resources can communicate. Limitations:
- **Not transitive:** A↔B and B↔C does NOT mean A↔C
- **Address spaces cannot overlap**
- **Non-gateway transit** must be configured explicitly
- Can work across regions (Global VNet Peering) and subscriptions

---

### Q17: What is the difference between NSG and Azure Firewall?
**A:**
| Feature | NSG | Azure Firewall |
|---------|-----|---------------|
| Layer | 3-4 (IP, port) | 3-7 (IP, port, FQDN, URL) |
| Cost | Free | ~$1.25/hr |
| Intelligence | Basic rules | Threat intelligence |
| Logging | Flow logs | Full logging |
| Use case | Subnet/NIC filtering | Centralized enterprise security |

---

### Q18: How does Azure Load Balancer differ from Application Gateway?
**A:**
- **Load Balancer:** Layer 4 (TCP/UDP), distributes traffic by IP+port, no URL awareness
- **Application Gateway:** Layer 7 (HTTP/HTTPS), URL-based routing, SSL termination, WAF

Use Load Balancer for non-HTTP traffic, Application Gateway for web applications.

---

### Q19: What is a Private Endpoint?
**A:** Private Endpoint brings an Azure service (like Storage, SQL) **into your VNet with a private IP**. Traffic stays on Microsoft's network, never goes over the internet. More secure than Service Endpoints.

---

### Q20: Explain the NSG rule evaluation process.
**A:** NSG rules are evaluated by **priority** (lowest number = highest priority):
1. Check inbound/outbound rules in order of priority
2. First matching rule wins
3. If subnet NSG and NIC NSG both exist, traffic must pass **both**
4. Default rules (AllowVNet, AllowLB, DenyAll) exist at lowest priority

---

## Monitoring

### Q21: How do you set up monitoring for Azure resources?
**A:**
1. Enable **Diagnostic Settings** → send logs/metrics to Log Analytics
2. Create **Alerts** for critical metrics (CPU, memory, errors)
3. Use **Application Insights** for web apps
4. Build **Dashboards** for team visibility
5. Set up **Action Groups** (email, SMS, webhook) for notifications

---

### Q22: What is KQL and how is it used?
**A:** Kusto Query Language (KQL) is used in **Log Analytics** to query log data. Example:
```kusto
// Find all errors in the last 24 hours
AzureDiagnostics
| where TimeGenerated > ago(24h)
| where Level == "Error"
| summarize count() by ResourceType
```

---

### Q23: What is the difference between Azure Monitor Metrics and Logs?
**A:**
- **Metrics:** Numerical values at regular intervals (CPU %, memory). Lightweight, real-time, 93-day retention
- **Logs:** Detailed text records of events. Stored in Log Analytics, queried with KQL, configurable retention

---

## Backup & Recovery

### Q24: How does Azure Backup work?
**A:** Azure Backup stores backups in a **Recovery Services Vault**. Features:
- Supports VMs, SQL, Files, Blobs
- **Incremental backups** (only changes are stored)
- **Instant restore** from snapshots (fast recovery)
- Configurable retention (daily, weekly, monthly, yearly)
- **Geo-redundant** (GRS) by default

---

### Q25: What is the difference between Azure Backup and Azure Site Recovery?
**A:**
- **Azure Backup:** Backs up data, restores individual files/VMs. RPO: hours
- **Azure Site Recovery (ASR):** Replicates entire VMs to another region. RPO: minutes. Used for disaster recovery with automated failover
