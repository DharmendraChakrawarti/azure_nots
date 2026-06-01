# 🏭 Azure Real-World Production Interview Q&A

### Q1: How do you handle a production outage in Azure?
**A:**
1. **Detect:** Automated alerts (Azure Monitor, PagerDuty) notify on-call team
2. **Assess:** Check Azure Service Health – is it Azure's issue or ours?
3. **Communicate:** Update status page, notify stakeholders
4. **Mitigate:** 
   - If region outage → Failover to secondary region (ASR, Traffic Manager)
   - If app issue → Roll back to last known good deployment
   - If DB issue → Point-in-time restore
5. **Resolve:** Fix root cause
6. **Post-mortem:** Document what happened, why, and how to prevent it

---

### Q2: How do you implement blue-green deployments in Azure?
**A:**
- **App Service:** Use **deployment slots** (staging → swap → production)
- **AKS:** Deploy new version alongside old, switch Ingress/Service
- **VMs:** Use two VMSS behind a Load Balancer, switch traffic
- **Azure Front Door:** Route traffic between two backends

Benefits: Zero downtime, instant rollback (swap back).

---

### Q3: How do you manage secrets in production?
**A:**
1. **Azure Key Vault** for all secrets, keys, and certificates
2. **Managed Identities** for service-to-service auth (no secrets in code)
3. **Key Vault References** in App Service/Functions (auto-fetched)
4. **Automatic rotation** for keys and passwords
5. **Never** store secrets in code, config files, or pipeline variables
6. **Audit** Key Vault access via diagnostic logs

---

### Q4: How do you ensure high availability for a production database?
**A:**
- **Azure SQL:** Use **auto-failover groups** with a secondary in another region
- **Cosmos DB:** Enable **multi-region writes** for active-active
- **PostgreSQL/MySQL:** Use **zone-redundant HA** (flexible server)
- **Redis Cache:** Use **Premium tier** with geo-replication
- Test **failover** regularly
- Set up **read replicas** to offload read traffic

---

### Q5: How do you handle configuration differences between environments?
**A:**
1. **App Service:** Use **App Settings** (environment-specific, not in code)
2. **AKS:** Use **ConfigMaps** for non-sensitive config, **Secrets** for sensitive
3. **Functions:** Use **Application Settings** per slot
4. **IaC:** Use different **tfvars** (Terraform) or **parameter files** (Bicep) per environment
5. **Feature flags:** Azure App Configuration with feature management

---

### Q6: You need to deploy an application that must comply with GDPR. What do you consider?
**A:**
1. **Data residency:** Deploy in **EU regions** (West Europe, North Europe)
2. **Data encryption:** At rest (SSE, TDE) and in transit (TLS 1.2)
3. **Access control:** Least privilege RBAC, MFA, Conditional Access
4. **Data protection:** Azure Information Protection for classification
5. **Right to erasure:** Implement data deletion capabilities
6. **Audit logging:** Activity Logs, diagnostic logs, Sentinel
7. **Compliance dashboard:** Defender for Cloud → Regulatory Compliance (GDPR)
8. **DPA:** Microsoft Data Processing Agreement

---

### Q7: How do you implement monitoring and alerting for a production environment?
**A:**
```
Layer 1: Infrastructure Monitoring
  - Azure Monitor → VM metrics (CPU, memory, disk)
  - Alerts → Action Groups (email, SMS, PagerDuty)

Layer 2: Application Monitoring
  - Application Insights → Response times, errors, dependencies
  - Custom dashboards → Team visibility

Layer 3: Security Monitoring
  - Microsoft Sentinel → Threat detection
  - Defender for Cloud → Security posture

Layer 4: Business Monitoring
  - Custom events/metrics → Business KPIs
  - Power BI → Executive dashboards
```

---

### Q8: How do you manage infrastructure across multiple subscriptions?
**A:**
1. Use **Management Groups** to organize subscriptions
2. Apply **Azure Policy** at management group level (inherits to all subs)
3. Use **Azure Lighthouse** if managing for multiple tenants
4. Centralize **logging** in a single Log Analytics Workspace
5. Use **IaC** (Terraform/Bicep) with modular deployment across subscriptions
6. Implement consistent **tagging** and **naming conventions**
7. Use **budgets** per subscription for cost governance

---

### Q9: How do you handle certificate management in production?
**A:**
1. Store certificates in **Azure Key Vault**
2. Enable **automatic renewal** for Key Vault certificates
3. Use **App Service Managed Certificates** for custom domains (free!)
4. Use **Application Gateway** for SSL termination
5. For AKS: Use **cert-manager** with Let's Encrypt
6. Monitor certificate **expiry** with Azure Monitor alerts
7. Enforce **minimum TLS 1.2** on all services

---

### Q10: How do you perform capacity planning for Azure?
**A:**
1. **Baseline:** Monitor current resource utilization (CPU, memory, IOPS, network)
2. **Trends:** Analyze growth patterns over 3-6 months
3. **Peak analysis:** Identify traffic peaks and seasonal patterns
4. **Buffer:** Plan for 20-30% headroom above peak
5. **Auto-scaling:** Implement VMSS/App Service auto-scale for dynamic loads
6. **Testing:** Load test with Azure Load Testing
7. **Cost estimation:** Use Pricing Calculator for projected costs
8. **Reserved capacity:** Book RIs for baseline workloads

---

### Q11: How do you implement disaster recovery for a multi-tier application?
**A:**
```
Primary Region (East US)                Secondary Region (West US)
┌─────────────────────────┐            ┌─────────────────────────┐
│ Front Door (Global LB)   │            │                         │
│ App Gateway + WAF         │            │ App Gateway + WAF       │
│ App Service (3 instances) │  ←ASR→     │ App Service (standby)   │
│ Azure SQL (primary)       │  ←Geo-Rep→ │ Azure SQL (secondary)   │
│ Redis Cache               │  ←Geo-Rep→ │ Redis Cache             │
│ Blob Storage (RA-GRS)     │  ←Auto→    │ Blob Storage (read)     │
└─────────────────────────┘            └─────────────────────────┘
```

RTO: 15 minutes | RPO: 5 minutes

---

### Q12: How do you implement a GitOps workflow for AKS?
**A:**
1. Store Kubernetes manifests in **Git** (Azure Repos / GitHub)
2. Use **Flux** or **ArgoCD** on AKS to watch the Git repo
3. Changes to Git → Flux automatically applies to cluster
4. **Branch per environment:** `main` = prod, `develop` = staging
5. All changes go through **Pull Requests** (reviewed, approved)
6. No direct `kubectl apply` in production
7. Full **audit trail** in Git history

---

### Q13: How do you handle database migrations in production with zero downtime?
**A:**
1. Make migrations **backward compatible** (old and new code work)
2. Use **expand-and-contract** pattern:
   - Phase 1: Add new column (keep old column)
   - Phase 2: Deploy new code that writes to both
   - Phase 3: Migrate data from old to new column
   - Phase 4: Deploy code that only uses new column
   - Phase 5: Drop old column
3. Run migrations **before** deploying new app code
4. Test on staging database first
5. Have a **rollback plan** for each migration

---

### Q14: Your app needs to be SOC 2 compliant. What Azure features help?
**A:**
1. **Defender for Cloud:** Regulatory compliance dashboard (SOC 2 built-in)
2. **Azure Policy:** Enforce security controls
3. **Activity Logs + Diagnostic Logs:** Audit trail
4. **Microsoft Sentinel:** Security monitoring and incident response
5. **Key Vault:** Secrets management with audit logging
6. **RBAC + PIM:** Least privilege access control
7. **Encryption:** At rest and in transit (always on)
8. **Azure Trust Center:** Microsoft's compliance documentation
9. **Regular access reviews:** Azure AD Access Reviews

---

### Q15: How do you optimize costs for a production Azure environment?
**A:**
1. **Reserved Instances** for always-on VMs and databases (save 40-72%)
2. **Auto-scaling** to match demand (don't over-provision)
3. **Right-sizing** based on Azure Advisor recommendations
4. **Auto-shutdown** dev/test VMs outside work hours
5. **Spot VMs** for batch/test workloads
6. **Azure Hybrid Benefit** for existing licenses
7. **Lifecycle management** for storage (auto-tier to cool/archive)
8. **Delete orphaned resources** (unused disks, NICs, IPs)
9. **PaaS over IaaS** where possible (lower TCO)
10. **Weekly cost reviews** with the team
