# 🔐 Azure Identity and Access Management

## What is Identity & Access Management?

**In simple words:** It's about **who you are** (identity) and **what you can do** (access).

Think of it like a building:
- **Identity** = Your ID card (proves who you are)
- **Authentication** = Security guard checks your ID
- **Authorization** = Which rooms you're allowed to enter

---

## Azure Active Directory (Now called Microsoft Entra ID)

### What is Azure AD?

Azure AD is Microsoft's **cloud-based identity service**. It manages users, groups, and how they access applications.

> 💡 **Think of Azure AD as the "phonebook + security guard" for your organization.**

### Azure AD vs On-Prem Active Directory

| Feature | On-Prem AD | Azure AD (Entra ID) |
|---------|-----------|-------------------|
| Location | Your data center | Microsoft's cloud |
| Protocol | Kerberos, LDAP | OAuth 2.0, SAML, OpenID |
| Structure | OUs, Forests, Domains | Flat (no OUs/forests) |
| Device Mgmt | Group Policy | Intune / Conditional Access |
| Use case | Internal network | Cloud apps & services |

### Key Azure AD Concepts

| Concept | Meaning |
|---------|---------|
| **Tenant** | A dedicated instance of Azure AD for your organization |
| **Directory** | Same as tenant – your organization's Azure AD |
| **User** | A person with an identity (email + password) |
| **Group** | Collection of users for easier permission management |
| **Service Principal** | Identity for an application or service |
| **Managed Identity** | Azure automatically manages credentials for your app |

---

## Azure AD Plans

| Plan | Features |
|------|----------|
| **Free** | User mgmt, SSO (10 apps), basic reports |
| **P1** | Conditional Access, self-service password reset, dynamic groups |
| **P2** | P1 + Identity Protection + PIM (Privileged Identity Management) |

---

## Authentication Methods

### 1. Password-Based
- Traditional username + password
- Least secure method

### 2. Multi-Factor Authentication (MFA)
- **Something you know** (password)
- **Something you have** (phone, authenticator app)
- **Something you are** (fingerprint, face)

> 💡 MFA = Even if someone steals your password, they can't log in without your phone!

### 3. Passwordless Authentication
- Microsoft Authenticator app
- FIDO2 security keys
- Windows Hello (face/fingerprint)

### 4. Single Sign-On (SSO)
- Log in **once**, access **multiple applications**
- Example: Sign into Azure AD → automatically access Teams, SharePoint, and your custom apps

---

## Role-Based Access Control (RBAC)

### What is RBAC?

RBAC lets you control **who can do what** on Azure resources.

> 💡 **Think of RBAC like hotel key cards** – each card opens only certain doors.

### RBAC Components

```
Who?          →  Security Principal (User, Group, Service Principal)
What can do?  →  Role Definition (Reader, Contributor, Owner)
Where?        →  Scope (Management Group > Subscription > Resource Group > Resource)
```

### Built-in Roles

| Role | What They Can Do |
|------|-----------------|
| **Owner** | Full access + can assign roles to others |
| **Contributor** | Full access but **cannot** assign roles |
| **Reader** | Can only **view** resources (read-only) |
| **User Access Administrator** | Can only manage user access (assign roles) |

### RBAC Scope Hierarchy

```
Management Group (broadest)
  └── Subscription
       └── Resource Group
            └── Resource (narrowest)
```

> ⚠️ **Permissions are inherited downward.** If you assign "Contributor" at the subscription level, that user is Contributor for ALL resource groups and resources in that subscription.

### Custom Roles

If built-in roles don't fit, you can create **custom roles**:

```json
{
  "Name": "VM Restarter",
  "Description": "Can restart VMs only",
  "Actions": [
    "Microsoft.Compute/virtualMachines/restart/action",
    "Microsoft.Compute/virtualMachines/read"
  ],
  "NotActions": [],
  "AssignableScopes": ["/subscriptions/xxxx-xxxx"]
}
```

---

## Conditional Access

### What is Conditional Access?

It's like an **if-then rule** for login:

> **IF** a user does X, **THEN** enforce Y.

### Examples

| Condition (IF) | Action (THEN) |
|----------------|--------------|
| User logs in from unknown location | Require MFA |
| User uses unmanaged device | Block access or limit to browser-only |
| User is an admin | Always require MFA |
| User accesses sensitive app | Require compliant device |

### How It Works

```
User tries to log in
  → Azure AD checks identity
    → Conditional Access policies are evaluated
      → IF conditions match → THEN enforce controls
        → Grant access / Block / Require MFA
```

> ⚠️ **Requires Azure AD P1 or P2 license**

---

## Privileged Identity Management (PIM)

### What is PIM?

PIM lets you give **temporary admin access** instead of permanent access.

> 💡 **Think of it like a temporary pass** – you get admin rights for 2 hours, then it expires.

### Why PIM?

- Reduces risk of **permanent admin accounts** being compromised
- You must **activate** your role when you need it
- Access is **time-limited** (e.g., 1 hour, 4 hours)
- Requires **justification** for activation
- Can require **approval** from another admin

### PIM Workflow

```
User has "Eligible" role
  → User requests activation
    → Provides justification
      → (Optional) Approver approves
        → Role is active for X hours
          → Role automatically deactivates
```

> ⚠️ **Requires Azure AD P2 license**

---

## Managed Identities

### What are Managed Identities?

They let Azure resources **authenticate to other services without storing passwords** in your code.

> 💡 **No more hardcoding passwords or connection strings!**

### Two Types

| Type | Meaning | Example |
|------|---------|---------|
| **System-assigned** | Tied to ONE resource, deleted when resource is deleted | A VM accessing Key Vault |
| **User-assigned** | Independent identity, can be shared across resources | Multiple VMs accessing same Storage Account |

### Example Use Case

```
Your App (on a VM)
  → Uses Managed Identity (no password needed!)
    → Accesses Azure Key Vault
    → Accesses Azure SQL Database
    → Accesses Azure Storage
```

---

## Service Principals

### What is a Service Principal?

An **identity for your application** to access Azure resources (like a user account but for apps).

### When to Use?

- CI/CD pipelines (Azure DevOps, GitHub Actions)
- External applications accessing Azure
- Automation scripts

```bash
# Create a Service Principal with Azure CLI
az ad sp create-for-rbac --name "my-app" --role Contributor \
  --scopes /subscriptions/xxxx-xxxx
```

---

## Azure AD B2B and B2C

| Feature | B2B (Business to Business) | B2C (Business to Consumer) |
|---------|---------------------------|---------------------------|
| **Who** | External partners, vendors | End customers |
| **How** | Invite guest users to your Azure AD | Customers create their own accounts |
| **Login** | Uses their own organization's credentials | Social logins (Google, Facebook, etc.) |
| **Example** | Vendor accessing your SharePoint | Customers logging into your e-commerce app |

---

## Best Practices

1. ✅ **Always enable MFA** for all users (especially admins)
2. ✅ Use **groups** for RBAC assignments, not individual users
3. ✅ Follow **least privilege** – give minimum required permissions
4. ✅ Use **PIM** for admin roles instead of permanent assignments
5. ✅ Use **Managed Identities** instead of passwords in code
6. ✅ Enable **Conditional Access** for sensitive applications
7. ✅ **Review access regularly** using Access Reviews
8. ✅ Use **named locations** to whitelist trusted office IPs

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Azure AD (Entra ID) | Cloud identity service for users, groups, and apps |
| MFA | Extra login verification beyond just password |
| RBAC | Controls who can do what on Azure resources |
| Conditional Access | If-then rules for login (require MFA, block, etc.) |
| PIM | Temporary, just-in-time admin access |
| Managed Identity | Password-free auth for Azure resources |
| Service Principal | App identity for accessing Azure |
| B2B / B2C | External partner access / Customer login |
