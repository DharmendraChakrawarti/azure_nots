# ☁️ Azure Fundamentals Interview Q&A

## Basic Cloud Concepts

### Q1: What is cloud computing?
**A:** Cloud computing is **renting IT resources** (servers, storage, databases, networking) over the internet instead of buying and maintaining your own hardware. You pay only for what you use, like electricity.

---

### Q2: What are the three cloud service models?
**A:**
| Model | You Manage | Azure Manages | Example |
|-------|-----------|---------------|---------|
| **IaaS** | OS, Apps, Data | Hardware, Virtualization | Azure VMs |
| **PaaS** | Apps, Data | Everything else | App Service |
| **SaaS** | Nothing (just use it) | Everything | Microsoft 365 |

---

### Q3: What is the difference between public, private, and hybrid cloud?
**A:**
- **Public Cloud:** Resources shared among multiple customers on Azure's infrastructure
- **Private Cloud:** Dedicated infrastructure for one organization (on-prem or dedicated Azure)
- **Hybrid Cloud:** Combination of public + private cloud, connected together

---

### Q4: What is the difference between CapEx and OpEx?
**A:**
- **CapEx (Capital Expenditure):** Upfront cost to buy hardware (buying a server)
- **OpEx (Operational Expenditure):** Ongoing cost for services (monthly Azure bill)
- Cloud = OpEx model (pay-as-you-go)

---

## Azure Core Concepts

### Q5: What is an Azure Region?
**A:** A region is a **set of data centers** in a specific geographic area (e.g., East US, West Europe). Azure has **60+ regions** worldwide. Choosing the right region affects latency, compliance, and pricing.

---

### Q6: What are Availability Zones?
**A:** Availability Zones are **physically separate data centers within a region**, each with independent power, cooling, and networking. Deploying across zones gives **99.99% SLA** and protects against data center failures.

---

### Q7: What is a Region Pair?
**A:** Two Azure regions **paired together** for disaster recovery. If one region has a major outage, the paired region can take over. Example: East US ↔ West US.

---

### Q8: Explain Azure's account hierarchy.
**A:**
```
Azure Account → Management Groups → Subscriptions → Resource Groups → Resources
```
- **Management Groups:** Organize subscriptions
- **Subscriptions:** Billing boundary
- **Resource Groups:** Logical container for resources
- **Resources:** Individual services (VMs, Storage, etc.)

---

### Q9: What is Azure Resource Manager (ARM)?
**A:** ARM is the **management and deployment layer** for Azure. Every operation (Portal, CLI, PowerShell, API) goes through ARM. It handles authentication, authorization, and provides a consistent management experience.

---

### Q10: What is the difference between a Subscription and a Resource Group?
**A:**
- **Subscription:** A billing boundary. You get one bill per subscription. Used to separate environments (Dev/Prod) or departments
- **Resource Group:** A logical container within a subscription. Groups related resources together. Deleting an RG deletes everything inside

---

## Azure Services

### Q11: Name 5 core Azure services.
**A:**
1. **Azure Virtual Machines** – IaaS compute
2. **Azure App Service** – PaaS web hosting
3. **Azure Blob Storage** – Object storage
4. **Azure SQL Database** – Managed relational database
5. **Azure Virtual Network** – Private networking

---

### Q12: What is Azure Active Directory (Entra ID)?
**A:** Azure AD is Microsoft's **cloud-based identity and access management** service. It manages users, groups, and app access. It uses modern protocols (OAuth 2.0, SAML, OpenID Connect) unlike on-prem AD (Kerberos, LDAP).

---

### Q13: What are Azure SLAs?
**A:** SLA = Service Level Agreement. Microsoft's **uptime guarantee** for each service.
- 99.9% SLA = ~43 min downtime/month
- 99.99% SLA = ~4.3 min downtime/month
- Higher availability = use Availability Zones + redundant configurations

---

### Q14: What is Azure Marketplace?
**A:** An online store with **thousands of pre-built solutions** (VMs, apps, templates) from Microsoft and partners. Examples: WordPress, Jenkins, custom firewalls.

---

### Q15: How do you compare Azure CLI vs Azure PowerShell?
**A:**
- **Azure CLI:** Cross-platform (`az` commands), popular with Linux users
- **Azure PowerShell:** Uses `Az` module, popular with Windows admins
- Both can do the same things, choose based on your preference
- **Cloud Shell:** Browser-based, supports both (no local install needed)

---

## Security & Compliance

### Q16: What is the Shared Responsibility Model?
**A:** Security responsibility is **shared** between Microsoft and you:
- Microsoft is responsible for physical security, network infrastructure, and host OS
- You are **always responsible** for data, identities, and endpoints
- The split changes based on IaaS/PaaS/SaaS

---

### Q17: What is the difference between Authentication and Authorization?
**A:**
- **Authentication (AuthN):** Proving **who you are** (username + password + MFA)
- **Authorization (AuthZ):** Determining **what you can do** (RBAC roles)
- Authentication always happens first, then authorization

---

### Q18: What is RBAC?
**A:** Role-Based Access Control. A system to control **who can do what** on Azure resources. Uses three concepts:
- **Security principal** (who) → User, Group, Service Principal
- **Role definition** (what) → Owner, Contributor, Reader
- **Scope** (where) → Management Group, Subscription, RG, Resource

---

### Q19: What is Azure Policy?
**A:** A service to create **rules that resources must follow**. Example: "All VMs must be in East US." Policies can audit, deny, or modify resources that don't comply.

---

### Q20: What is the difference between Azure Policy and RBAC?
**A:**
- **RBAC:** Controls **who can do what** (permissions for people)
- **Azure Policy:** Controls **what can be done** (rules for resources)
- Example: RBAC says "John can create VMs." Policy says "VMs must be in East US."

---

## Pricing & Cost

### Q21: How does Azure pricing work?
**A:** Azure uses a **pay-as-you-go** model. You pay for:
- **Compute:** Per second/hour the VM runs
- **Storage:** Per GB stored
- **Data transfer:** Inbound is free, outbound costs money
- **Transactions:** Per operation (API calls)

---

### Q22: What tools are available for cost management?
**A:**
- **Pricing Calculator:** Estimate costs before deployment
- **TCO Calculator:** Compare on-prem vs Azure costs
- **Cost Management + Billing:** Track and analyze actual spending
- **Azure Advisor:** Free optimization recommendations
- **Budgets:** Set spending limits with alerts

---

### Q23: What are Reserved Instances?
**A:** A commitment to use a specific VM size for **1 or 3 years** in exchange for discounts up to **72%**. Best for predictable, always-on workloads.

---

### Q24: What is Azure Hybrid Benefit?
**A:** Bring your **existing Windows Server or SQL Server licenses** to Azure to save up to **40-55%** on VM costs. Requires Software Assurance.

---

### Q25: What are the differences between Azure free account tiers?
**A:**
- **$200 credit** for 30 days (try anything)
- **12 months** of popular services free (VMs, Storage, SQL)
- **55+ always-free** services (Functions, DevOps, etc.)
