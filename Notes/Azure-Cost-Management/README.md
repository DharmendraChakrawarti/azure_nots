# 💰 Azure Cost Management

## What is Azure Cost Management?

**In simple words:** Azure Cost Management helps you **track, analyze, and optimize** your Azure spending so you don't get a surprise bill.

> 💡 **Cost Management = Your Azure budget tracker.** See where money goes and how to save.

---

## How Azure Pricing Works

### Pay-As-You-Go

- **No upfront cost** – pay only for what you use
- Billed **per second/minute/hour** depending on the service
- Monthly billing cycle

### What Affects Cost?

| Factor | Example |
|--------|---------|
| **Resource type** | VM size, Storage tier, Database SKU |
| **Region** | East US is cheaper than Switzerland North |
| **Usage** | Hours running, GB stored, transactions |
| **Data transfer** | Inbound is free, outbound costs money |
| **License** | Windows costs more than Linux (for VMs) |

> ⚠️ **Inbound data is free. Outbound data costs money** (egress charges).

---

## Azure Pricing Calculator

- **Estimate costs before deploying** resources
- Available at [azure.microsoft.com/pricing/calculator](https://azure.microsoft.com/pricing/calculator)
- Add services, configure settings, see monthly estimate
- Export estimates as Excel

### TCO (Total Cost of Ownership) Calculator

- Compare **on-premises vs Azure** costs
- Includes: hardware, software, electricity, data center, IT labor
- Useful for making the case for cloud migration

---

## Azure Cost Management + Billing

### Cost Analysis

- **Visualize and analyze** your spending
- Filter by subscription, resource group, resource, tag, location
- View costs by day, month, or custom period
- View **accumulated** or **daily** costs

### Views

| View | What It Shows |
|------|-------------|
| **Accumulated costs** | Running total over time |
| **Daily costs** | Day-by-day spending |
| **Cost by service** | Which services cost the most |
| **Cost by resource** | Which resources cost the most |
| **Cost by location** | Spending per region |
| **Cost by tag** | Spending by department, project, etc. |

---

## Budgets and Alerts

### What are Budgets?

**Spending limits with alerts** – get notified when spending reaches a threshold.

```
Budget: $5,000/month

Alerts:
├── At 50% ($2,500) → Email notification
├── At 75% ($3,750) → Email + Teams notification
├── At 90% ($4,500) → Email + invoke Azure Function to stop non-critical resources
└── At 100% ($5,000) → Email to management
```

### Setting Up Budget Alerts

```bash
# Create a budget with Azure CLI
az consumption budget create \
  --budget-name "MonthlyBudget" \
  --amount 5000 \
  --time-grain monthly \
  --start-date 2024-01-01 \
  --end-date 2024-12-31 \
  --resource-group myRG
```

> ⚠️ **Budgets don't stop spending!** They only send alerts. To auto-stop resources, use Azure Automation or Functions triggered by budget alerts.

---

## Cost-Saving Strategies

### 1. Reserved Instances (RI)

| Duration | Savings |
|----------|---------|
| **1 year** | Up to **40%** savings |
| **3 years** | Up to **72%** savings |

- Commit to using a specific VM size for 1 or 3 years
- Pay upfront (all, partial, or monthly)
- Best for **predictable, always-on** workloads

### 2. Azure Savings Plan

- Similar to RI but more **flexible**
- Commit to a **dollar amount per hour** (not specific VM size)
- Applies across VM sizes, regions, and services
- Savings up to **65%**

### 3. Spot VMs

- Use **unused Azure capacity** at huge discounts
- Up to **90% savings**
- ⚠️ Can be **evicted with 30-second notice**
- Best for: Batch processing, testing, dev environments, stateless workloads

### 4. Azure Hybrid Benefit (AHB)

- Bring your **existing Windows Server or SQL Server licenses** to Azure
- Savings up to **40%** for Windows, **55%** for SQL
- Requires **Software Assurance**

### 5. Dev/Test Pricing

- **Reduced rates** for dev/test workloads
- No Windows license charges on VMs
- Discounted Azure services rates
- Must be in a **Dev/Test subscription** (linked to Visual Studio)

### 6. Right-Sizing

- Use **Azure Advisor** recommendations to downsize over-provisioned resources
- Example: "Your VM has been running at 5% CPU. Consider changing from D4s to B2s."

### 7. Auto-Shutdown

```bash
# Auto-shutdown VMs at 7 PM daily
az vm auto-shutdown \
  --resource-group myRG \
  --name myVM \
  --time 1900
```

### 8. Use PaaS Over IaaS

| IaaS (VM) | PaaS Alternative | Why PaaS is Cheaper |
|-----------|-------------------|-------------------|
| SQL Server on VM | Azure SQL Database | No VM to pay for, auto-scales |
| Web server on VM | Azure App Service | No infrastructure overhead |
| Redis on VM | Azure Cache for Redis | Managed, no patching |

### Cost Savings Summary

| Strategy | Savings | Best For |
|----------|---------|----------|
| Reserved Instances | Up to 72% | Always-on, predictable workloads |
| Savings Plan | Up to 65% | Flexible commitments |
| Spot VMs | Up to 90% | Interruptible workloads |
| Hybrid Benefit | Up to 55% | Existing Microsoft licenses |
| Dev/Test Pricing | ~40% | Development environments |
| Right-sizing | 20-50% | Over-provisioned resources |
| Auto-shutdown | Variable | Dev/test VMs |

---

## Azure Advisor (Cost Recommendations)

Azure Advisor gives **free recommendations** to save money:

| Recommendation | Action |
|---------------|--------|
| Unused resources | Delete unused disks, public IPs, NICs |
| Right-sizing | Downsize over-provisioned VMs |
| Reserved Instances | Buy RIs for always-on VMs |
| Orphaned resources | Resources without parent (orphaned disks) |
| Idle resources | VMs with very low CPU utilization |

---

## Tags for Cost Tracking

Use **tags** to allocate costs to teams, projects, and departments:

```
Tags:
  Department: Engineering → Filter cost by department
  Project: WebApp        → Filter cost by project
  Environment: Production → Filter cost by environment
  CostCenter: CC-1234    → Charge back to specific cost center
```

> ✅ Enforce tags with **Azure Policy** so no resource is created without cost tags.

---

## Azure Cost Export

- **Export cost data** to a Storage Account automatically
- Schedule daily, weekly, or monthly exports
- Format: CSV
- Feed into Power BI or your own analytics

---

## Cost Management Best Practices

1. ✅ Set up **budgets with alerts** for every subscription
2. ✅ Use **Reserved Instances** for predictable workloads (save up to 72%)
3. ✅ Enable **auto-shutdown** on dev/test VMs
4. ✅ Review **Azure Advisor** cost recommendations weekly
5. ✅ Use **tags** for cost allocation and tracking
6. ✅ **Right-size** VMs based on actual usage
7. ✅ Use **Spot VMs** for interruptible workloads
8. ✅ Choose the **right pricing tier** (don't over-provision)
9. ✅ Use **PaaS** instead of IaaS when possible
10. ✅ Review costs **weekly** using Cost Analysis
11. ✅ Use **Azure Hybrid Benefit** if you have existing licenses
12. ✅ Delete **unused resources** (orphaned disks, NICs, public IPs)

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Cost Analysis | Visualize and analyze Azure spending |
| Budgets | Set spending limits with alerts |
| Reserved Instances | 1-3 year commitment for up to 72% savings |
| Savings Plan | Flexible hourly commitment for up to 65% savings |
| Spot VMs | Use unused capacity for up to 90% savings |
| Hybrid Benefit | Bring existing licenses for up to 55% savings |
| Azure Advisor | Free cost optimization recommendations |
| Tags | Track costs by department, project, environment |
| Right-sizing | Match resource size to actual usage |
