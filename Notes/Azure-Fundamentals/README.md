# ☁️ Azure Fundamentals

## What is Cloud Computing?

**In simple words:** Instead of buying and maintaining your own computers/servers, you **rent** them from Microsoft (Azure). You pay only for what you use – like electricity.

### Three Types of Cloud Services

| Type | What It Means | Example | You Manage |
|------|--------------|---------|------------|
| **IaaS** (Infrastructure as a Service) | You rent raw servers, storage, network | Azure VMs | OS, apps, data |
| **PaaS** (Platform as a Service) | You get a ready platform, just deploy code | Azure App Service | Only your code & data |
| **SaaS** (Software as a Service) | Ready-to-use software | Microsoft 365, Teams | Nothing (just use it) |

> 💡 **Easy way to remember:**  
> - IaaS = You build the house (Azure gives you land)  
> - PaaS = You move into a furnished apartment  
> - SaaS = You stay at a hotel  

---

## Cloud Deployment Models

| Model | Meaning | Example |
|-------|---------|---------|
| **Public Cloud** | Everything runs on Azure's data centers | Azure, AWS, GCP |
| **Private Cloud** | You run your own cloud in your data center | Azure Stack |
| **Hybrid Cloud** | Mix of public + private | On-prem connected to Azure |

---

## What is Azure?

Azure is **Microsoft's cloud platform** with **200+ services** for computing, storage, databases, AI, networking, and more.

- Launched in **2010**
- Available in **60+ regions** worldwide
- Used by 95% of Fortune 500 companies

---

## Azure Geography & Regions

### Region
A **region** is a set of data centers in a specific geographic area.  
Example: **East US**, **West Europe**, **Central India**

### Availability Zone
- **Physical separate buildings** within a region
- Each zone has its own power, cooling, and network
- If one zone goes down, others keep running
- Minimum **3 zones** per enabled region

```
Region: East US
├── Zone 1 (Building A)
├── Zone 2 (Building B)
└── Zone 3 (Building C)
```

### Region Pair
- Two regions **paired together** for disaster recovery
- Example: East US ↔ West US, North Europe ↔ West Europe
- If one entire region fails, the paired region takes over

---

## Azure Account Hierarchy

```
Azure Account (root)
└── Management Groups (optional – for organizing)
    └── Subscriptions (billing boundary)
        └── Resource Groups (logical containers)
            └── Resources (VMs, Storage, DBs, etc.)
```

### Subscription
- **Billing boundary** – each subscription gets its own bill
- A company may have multiple subscriptions (Dev, Test, Prod)
- One Azure account can have **multiple subscriptions**

### Resource Group
- A **container** that holds related resources
- Every resource **must** belong to a resource group
- A resource can only be in **one** resource group at a time
- Deleting a resource group **deletes everything** inside it

> ⚠️ **Important:** Resource groups are NOT a billing boundary – subscriptions are!

---

## Azure Resource Manager (ARM)

ARM is the **management layer** for Azure. Every action you take goes through ARM.

```
You → (Portal / CLI / PowerShell / API) → ARM → Azure Resources
```

- Provides **consistent management** regardless of the tool you use
- Handles **authentication and authorization**
- Supports **templates** (ARM Templates / Bicep) for Infrastructure as Code

---

## Azure Portal, CLI, and PowerShell

| Tool | What It Is | Best For |
|------|-----------|----------|
| **Azure Portal** | Web-based GUI (portal.azure.com) | Beginners, visual tasks |
| **Azure CLI** | Command-line tool (`az` commands) | Linux users, scripting |
| **Azure PowerShell** | PowerShell module (`Az` module) | Windows admins, scripting |
| **Azure Cloud Shell** | Browser-based terminal (Bash or PS) | Quick tasks without local setup |

### Quick Examples

```bash
# Azure CLI – Create a resource group
az group create --name myRG --location eastus

# Azure CLI – List all VMs
az vm list --output table
```

```powershell
# PowerShell – Create a resource group
New-AzResourceGroup -Name myRG -Location eastus

# PowerShell – List all VMs
Get-AzVM
```

---

## Azure Marketplace

- An **online store** for ready-to-use solutions
- Contains VMs, apps, templates, and services from Microsoft + partners
- Example: WordPress on VM, Jenkins server, custom firewalls

---

## Key Benefits of Azure Cloud

| Benefit | Meaning |
|---------|---------|
| **High Availability** | Your app stays running (99.9%+ uptime SLAs) |
| **Scalability** | Add more resources when needed |
| **Elasticity** | Automatically scale up/down based on demand |
| **Agility** | Deploy resources in minutes, not months |
| **Geo-distribution** | Deploy close to your users worldwide |
| **Disaster Recovery** | Built-in backup & recovery options |
| **Pay-as-you-go** | No upfront cost, pay only for what you use |

### Vertical vs Horizontal Scaling

| Type | What It Means | Example |
|------|--------------|---------|
| **Vertical (Scale Up)** | Make the server bigger (more CPU/RAM) | 2 CPU → 8 CPU |
| **Horizontal (Scale Out)** | Add more servers | 1 VM → 5 VMs |

---

## CapEx vs OpEx

| | CapEx (Capital Expenditure) | OpEx (Operational Expenditure) |
|--|---------------------------|-------------------------------|
| **What** | Buy hardware upfront | Rent resources monthly |
| **Example** | Buy a server for ₹5 lakhs | Pay ₹5,000/month on Azure |
| **Risk** | High (what if you don't need it?) | Low (cancel anytime) |
| **Cloud** | Traditional on-premises | Azure / AWS / GCP |

> 💡 **Cloud = OpEx.** You shift from buying to renting.

---

## Azure Free Account

- **12 months** of popular free services (VMs, Storage, SQL)
- **₹14,500 (or $200) credit** for first 30 days
- **55+ always-free services** (like Azure Functions, Azure DevOps)
- No credit card charge unless you upgrade

---

## Azure SLA (Service Level Agreement)

SLA = Microsoft's promise of **uptime percentage**.

| SLA | Downtime per Month | Downtime per Year |
|-----|-------------------|-------------------|
| 99% | 7.2 hours | 3.65 days |
| 99.9% | 43.8 minutes | 8.76 hours |
| 99.95% | 21.9 minutes | 4.38 hours |
| 99.99% | 4.3 minutes | 52.6 minutes |

> To increase SLA: Use **Availability Zones**, **multiple regions**, and **redundant configurations**.

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Cloud Computing | Renting IT resources instead of buying |
| IaaS / PaaS / SaaS | Levels of how much you manage vs Azure manages |
| Region | Data center location |
| Availability Zone | Separate buildings in a region for fault tolerance |
| Subscription | Billing boundary in Azure |
| Resource Group | Logical container for resources |
| ARM | Central management layer for all Azure operations |
| SLA | Microsoft's uptime guarantee |
