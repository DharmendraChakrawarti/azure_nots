# 🏛️ Azure Governance

## What is Azure Governance?

**In simple words:** Governance = **rules and policies** to keep your Azure environment organized, secure, and cost-effective.

> 💡 **Think of governance like traffic rules** – without them, everything would be chaotic. Governance ensures everyone follows the same standards.

---

## Management Groups

### What are Management Groups?

**Containers above subscriptions** that let you organize and apply policies across multiple subscriptions.

```
Root Management Group
├── Production MG
│   ├── Subscription: Prod-App1
│   └── Subscription: Prod-App2
├── Development MG
│   ├── Subscription: Dev-Team1
│   └── Subscription: Dev-Team2
└── Sandbox MG
    └── Subscription: Sandbox
```

### Key Facts

- Up to **6 levels** of depth (excluding root)
- Each directory has a single **root management group**
- Policies applied at MG level **inherit down** to all subscriptions
- RBAC roles assigned at MG level apply to all children
- Up to **10,000 management groups** per directory

---

## Azure Policy

### What is Azure Policy?

A service that lets you create **rules (policies)** that Azure resources must follow.

> 💡 **Azure Policy = A rule book.** "All VMs must have backups enabled." If a VM doesn't, Policy will flag it or block it.

### How It Works

```
Define Policy → Assign to Scope → Azure evaluates → Compliant or Non-compliant
```

### Policy Effects

| Effect | What Happens |
|--------|-------------|
| **Audit** | Allows the resource but flags it as non-compliant |
| **Deny** | Blocks the resource from being created/modified |
| **Append** | Adds settings to the resource (e.g., add a tag) |
| **Modify** | Changes properties on existing resources |
| **DeployIfNotExists** | Deploys a resource if it doesn't exist |
| **AuditIfNotExists** | Audits if a related resource doesn't exist |
| **Disabled** | Policy exists but is not enforced |

### Common Built-in Policies

| Policy | What It Does |
|--------|-------------|
| Allowed locations | Restrict where resources can be created |
| Allowed VM sizes | Only allow specific VM sizes |
| Require tag on resources | Force teams to add tags |
| Inherit tag from resource group | Auto-copy tags from RG to resources |
| Not allowed resource types | Block specific resource types |
| Require encryption | Ensure storage/disk encryption |

### Policy Example (JSON)

```json
{
  "if": {
    "allOf": [
      { "field": "type", "equals": "Microsoft.Compute/virtualMachines" },
      { "field": "location", "notIn": ["eastus", "westus"] }
    ]
  },
  "then": {
    "effect": "deny"
  }
}
```
> This policy **denies VM creation** outside East US and West US regions.

### Policy Initiative (Policy Set)

A **group of related policies** bundled together.

Example: "CIS Benchmark" initiative contains 100+ individual policies for security compliance.

```
Initiative: "Security Baseline"
├── Policy: Require disk encryption
├── Policy: Require HTTPS on web apps
├── Policy: Enable auditing on SQL databases
└── Policy: Require NSG on subnets
```

---

## Azure Blueprints

### What is Azure Blueprints?

A way to **package and deploy** a complete environment (policies, RBAC, ARM templates, resource groups) in one shot.

> 💡 **Blueprint = A stamp.** Stamp out the same environment setup every time a new team needs a subscription.

### What a Blueprint Contains

| Component | Example |
|-----------|---------|
| **Policy Assignments** | "All resources must be in East US" |
| **RBAC Assignments** | "DevOps team gets Contributor role" |
| **ARM Templates** | Deploy VNet, NSG, Key Vault |
| **Resource Groups** | Create standard resource groups |

### Blueprint vs ARM Template

| Feature | Blueprint | ARM Template |
|---------|-----------|-------------|
| Includes policies | ✅ | ❌ |
| Includes RBAC | ✅ | ❌ |
| Versioned | ✅ | Manual |
| Tracks deployment | ✅ (relationship maintained) | ❌ |
| Use case | Full environment setup | Deploy specific resources |

> ⚠️ **Note:** Azure Blueprints is being **deprecated** in favor of using Azure Policy, Bicep/ARM templates, and deployment stacks together.

---

## Resource Tags

### What are Tags?

**Key-value pairs** you attach to resources for organization, cost tracking, and automation.

```
Resource: prod-web-vm
Tags:
  Environment: Production
  Department: Engineering
  CostCenter: CC-1234
  Owner: john@company.com
  Project: WebApp
```

### Why Use Tags?

| Purpose | How |
|---------|-----|
| **Cost tracking** | Filter costs by tag (e.g., by department) |
| **Automation** | Scripts target resources by tag |
| **Governance** | Policies enforce tagging |
| **Organization** | Group and search resources |

### Tagging Best Practices

1. Define a **standard tagging convention** (document it!)
2. Use Azure Policy to **enforce required tags**
3. Common tags to use:

| Tag | Example Value |
|-----|--------------|
| `Environment` | Production, Staging, Dev |
| `Owner` | john@company.com |
| `Department` | Engineering, Finance |
| `CostCenter` | CC-1234 |
| `Project` | WebApp, DataPipeline |
| `CreatedBy` | Terraform, Manual |
| `ExpiryDate` | 2024-12-31 |

---

## Resource Locks

### What are Resource Locks?

**Prevent accidental deletion or modification** of critical resources.

| Lock Type | Can Read? | Can Modify? | Can Delete? |
|-----------|-----------|-------------|-------------|
| **ReadOnly** | ✅ | ❌ | ❌ |
| **CanNotDelete** | ✅ | ✅ | ❌ |

### How Locks Work

- Applied at **resource, resource group, or subscription** level
- **Inherited** by child resources
- Even **Owners** can't delete a locked resource (must remove lock first)
- Only **Owner** and **User Access Administrator** can manage locks

```bash
# Create a delete lock
az lock create --name "no-delete" --lock-type CanNotDelete \
  --resource-group myRG
```

---

## Azure Cost Management

Quick overview (detailed notes in Azure-Cost-Management folder):

- Track and analyze costs
- Set **budgets** and alerts
- View **cost recommendations** from Advisor
- Use tags for **cost allocation**

---

## Compliance and Standards

Azure supports compliance with:

| Standard | Description |
|----------|-------------|
| **ISO 27001** | Information security management |
| **SOC 1, 2, 3** | Service organization controls |
| **PCI-DSS** | Payment card industry security |
| **HIPAA** | Healthcare data protection |
| **GDPR** | EU data protection regulation |
| **FedRAMP** | US government cloud security |
| **NIST** | National Institute of Standards |

> Check compliance in **Defender for Cloud → Regulatory Compliance** dashboard.

---

## Azure Lighthouse

- **Cross-tenant management** – manage multiple tenants from one place
- Used by **Managed Service Providers (MSPs)**
- Customers delegate access to their Azure resources
- Full RBAC controls and audit logging

---

## Best Practices

1. ✅ Use **Management Groups** to organize subscriptions
2. ✅ Apply **Azure Policies** at the management group level
3. ✅ Enforce **mandatory tags** using policy
4. ✅ Use **Resource Locks** on production resources
5. ✅ Define a **naming convention** for all resources
6. ✅ Use **initiatives** to group related policies
7. ✅ Review **compliance dashboards** regularly
8. ✅ Use **budgets and alerts** for cost governance

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Management Groups | Organize subscriptions into a hierarchy |
| Azure Policy | Enforce rules on Azure resources |
| Policy Initiative | Group of related policies |
| Blueprints | Package policies + RBAC + templates for deployment |
| Tags | Key-value pairs for organizing and tracking resources |
| Resource Locks | Prevent accidental deletion or modification |
| Compliance | Meet industry standards (ISO, SOC, PCI, etc.) |
