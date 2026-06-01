# 📝 Azure Certifications Guide

## Azure Certification Path

```
                         ┌──────────────────────┐
                         │  AZ-305 Solutions     │
                         │  Architect Expert     │
                         └──────────┬───────────┘
                                    │ (requires AZ-104)
                    ┌───────────────┼───────────────┐
                    │               │               │
           ┌────────┴──────┐ ┌─────┴──────┐ ┌─────┴──────────┐
           │  AZ-104       │ │ AZ-500     │ │ AZ-400         │
           │  Administrator│ │ Security   │ │ DevOps Engineer│
           └────────┬──────┘ └────────────┘ └────────────────┘
                    │
           ┌────────┴──────┐
           │  AZ-900       │
           │  Fundamentals │ ← Start Here!
           └───────────────┘
```

---

## AZ-900: Azure Fundamentals

### Overview

| Detail | Info |
|--------|------|
| **Level** | Beginner |
| **Cost** | $99 USD |
| **Duration** | 45 minutes |
| **Passing Score** | 700/1000 |
| **Questions** | 40-60 questions |
| **Format** | Multiple choice, drag-drop, yes/no |
| **Prerequisite** | None |

### Exam Topics

| Domain | Weight |
|--------|--------|
| Cloud concepts | 25-30% |
| Azure architecture & services | 35-40% |
| Azure management & governance | 30-35% |

### What to Study

1. **Cloud concepts:** IaaS, PaaS, SaaS, public/private/hybrid cloud, CapEx vs OpEx
2. **Core services:** VMs, App Service, Functions, Storage, VNet, Azure AD
3. **Management:** Cost Management, Policy, RBAC, Resource Locks, Tags
4. **Security:** NSG, DDoS, Firewall, Key Vault, Defender for Cloud

### Tips

- ✅ Read Microsoft Learn modules (free)
- ✅ Take the free AZ-900 practice assessments
- ✅ Understand concepts, not just memorize
- ✅ Know the difference between IaaS/PaaS/SaaS with examples
- ✅ Understand pricing models and SLAs

---

## AZ-104: Azure Administrator

### Overview

| Detail | Info |
|--------|------|
| **Level** | Intermediate |
| **Cost** | $165 USD |
| **Duration** | 100 minutes |
| **Passing Score** | 700/1000 |
| **Questions** | 40-60 questions + labs |
| **Format** | Multiple choice, labs, case studies |
| **Prerequisite** | AZ-900 recommended (not required) |

### Exam Topics

| Domain | Weight |
|--------|--------|
| Manage Azure identities & governance | 20-25% |
| Implement & manage storage | 15-20% |
| Deploy & manage Azure compute | 20-25% |
| Implement & manage virtual networking | 15-20% |
| Monitor & maintain Azure resources | 10-15% |

### What to Study

1. **Identity:** Azure AD, RBAC, custom roles, PIM, Conditional Access
2. **Storage:** Blob tiers, redundancy (LRS/ZRS/GRS), SAS tokens, Azure Files
3. **Compute:** VMs, VMSS, App Service, ACI, deployment slots
4. **Networking:** VNet, subnets, NSG, peering, VPN, Load Balancer, App Gateway
5. **Monitoring:** Azure Monitor, Log Analytics (KQL), Alerts, Diagnostic settings

### Tips

- ✅ **Hands-on labs are critical** – practice in a free Azure account
- ✅ Learn **Azure CLI and PowerShell** commands
- ✅ Master **networking** (VNet, NSG, peering, VPN) – heavily tested
- ✅ Practice **KQL queries** for Log Analytics
- ✅ Know how to configure **backup and recovery**
- ✅ Understand **Availability Sets vs Availability Zones**

---

## AZ-305: Azure Solutions Architect Expert

### Overview

| Detail | Info |
|--------|------|
| **Level** | Expert |
| **Cost** | $165 USD |
| **Duration** | 100 minutes |
| **Passing Score** | 700/1000 |
| **Questions** | 40-60 questions + case studies |
| **Format** | Case studies, multiple choice, drag-drop |
| **Prerequisite** | AZ-104 required |

### Exam Topics

| Domain | Weight |
|--------|--------|
| Design identity, governance, monitoring | 25-30% |
| Design data storage solutions | 25-30% |
| Design business continuity solutions | 10-15% |
| Design infrastructure solutions | 25-30% |

### What to Study

1. **Architecture patterns:** N-tier, microservices, event-driven
2. **Data solutions:** When to use SQL vs Cosmos vs Blob vs Data Lake
3. **Security design:** Network security, identity, encryption, Key Vault
4. **HA/DR design:** RTO/RPO, geo-replication, Traffic Manager, Front Door
5. **Cost optimization:** Right-sizing, reserved instances, design for cost

### Tips

- ✅ Focus on **design decisions**, not implementation details
- ✅ Read the **Well-Architected Framework** thoroughly
- ✅ Practice **case studies** – they test design thinking
- ✅ Know **when to use which service** (this is the most important skill)
- ✅ Understand **trade-offs** (cost vs performance vs security)

---

## AZ-400: DevOps Engineer Expert

### Overview

| Detail | Info |
|--------|------|
| **Level** | Expert |
| **Cost** | $165 USD |
| **Prerequisite** | AZ-104 or AZ-204 |

### Key Topics

- Azure DevOps Pipelines (YAML)
- Git branching strategies
- CI/CD practices
- Infrastructure as Code (Terraform, Bicep)
- Container deployment (Docker, AKS)
- Monitoring and feedback

---

## AZ-500: Azure Security Technologies

### Overview

| Detail | Info |
|--------|------|
| **Level** | Intermediate |
| **Cost** | $165 USD |
| **Prerequisite** | AZ-104 recommended |

### Key Topics

- Azure AD security (MFA, Conditional Access, PIM)
- Network security (NSG, Firewall, DDoS, WAF)
- Data encryption and Key Vault
- Microsoft Defender for Cloud
- Microsoft Sentinel (SIEM/SOAR)
- Compliance and governance

---

## General Exam Tips

### Before the Exam

1. 📚 Complete **Microsoft Learn** learning paths (free)
2. 🔬 Do **hands-on labs** (Azure free account, Microsoft Learn sandbox)
3. 📝 Take **practice tests** (Microsoft official + third party)
4. 🔄 Review topics you're **weak in**
5. 📖 Read the **exam study guide** on Microsoft Learn

### During the Exam

1. ⏱️ **Manage time** – don't spend too long on one question
2. 🔖 **Flag questions** you're unsure about and come back
3. 📖 **Read carefully** – watch for words like "NOT", "LEAST", "MOST"
4. ❌ **Eliminate wrong answers** first (especially with 4+ options)
5. 🧪 **Lab questions** – don't overthink, follow the requirements

### Exam Strategies

| Question Type | Strategy |
|--------------|----------|
| Multiple choice | Eliminate obviously wrong answers first |
| Case study | Read requirements carefully, focus on constraints |
| Drag and drop | Get the sequence/pairing right |
| Yes/No series | Each question is independent |
| Lab | Follow instructions exactly, verify your work |

---

## Free Study Resources

| Resource | Link |
|----------|------|
| Microsoft Learn | learn.microsoft.com |
| Azure free account | azure.microsoft.com/free |
| Microsoft Practice Assessments | learn.microsoft.com/credentials |
| Azure documentation | docs.microsoft.com/azure |
| Azure Architecture Center | docs.microsoft.com/azure/architecture |
| Azure Friday (videos) | youtube.com – Azure Friday |

---

## Certification Renewal

- Certifications are valid for **1 year**
- Renew by taking a **free online assessment** on Microsoft Learn
- Available **6 months before expiry**
- Can retake if you fail (no cost)

---

## Recommended Study Path

### Beginner (0-3 months)
```
Month 1: Study Azure Fundamentals
Month 2: Take AZ-900 exam
Month 3: Start hands-on labs
```

### Intermediate (3-6 months)
```
Month 3-4: Study Azure Administration
Month 5: Hands-on labs + practice tests
Month 6: Take AZ-104 exam
```

### Expert (6-12 months)
```
Month 6-8: Study Solutions Architecture
Month 9: Case studies + practice
Month 10: Take AZ-305 exam
Month 11-12: Specialize (Security/DevOps)
```

---

## Summary

| Certification | Level | Key Focus |
|--------------|-------|-----------|
| AZ-900 | Beginner | Cloud concepts, core services |
| AZ-104 | Intermediate | Azure administration & management |
| AZ-305 | Expert | Solution design & architecture |
| AZ-400 | Expert | DevOps practices & CI/CD |
| AZ-500 | Intermediate | Security technologies |
