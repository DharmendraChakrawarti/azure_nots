# 🛡️ Azure Security

## What is Azure Security?

**In simple words:** Azure Security is about **protecting your cloud resources** from threats, unauthorized access, and data breaches.

> 💡 Think of security as **locks, alarms, and cameras** for your cloud house.

---

## Shared Responsibility Model

In the cloud, security is a **shared job** between Microsoft and you.

| Responsibility | On-Prem | IaaS | PaaS | SaaS |
|---------------|---------|------|------|------|
| Physical security | You | Microsoft | Microsoft | Microsoft |
| Network controls | You | You | Microsoft | Microsoft |
| OS patching | You | You | Microsoft | Microsoft |
| Application | You | You | You | Microsoft |
| Identity & Access | You | You | You | You |
| Data | You | You | You | You |

> ⚠️ **YOU are always responsible for:** Data, identity & access management, and endpoint devices.

---

## Microsoft Defender for Cloud

### What is Defender for Cloud?

A **unified security management system** that provides:
- **Security posture assessment** (are you configured securely?)
- **Threat protection** (detecting and blocking attacks)

> 💡 **Defender for Cloud = Your security advisor + bodyguard.**

### Key Features

| Feature | What It Does |
|---------|-------------|
| **Secure Score** | A number (0-100%) showing how secure your setup is |
| **Recommendations** | Actionable steps to improve security |
| **Regulatory Compliance** | Check compliance against standards (ISO, SOC, PCI-DSS) |
| **Defender Plans** | Advanced threat protection for specific services |

### Defender Plans

| Plan | Protects |
|------|----------|
| **Defender for Servers** | VMs and physical servers |
| **Defender for Storage** | Storage accounts |
| **Defender for SQL** | SQL databases |
| **Defender for Containers** | AKS, ACR, container images |
| **Defender for App Service** | Web apps |
| **Defender for Key Vault** | Secrets and keys |
| **Defender for DNS** | DNS queries |
| **Defender for ARM** | Azure Resource Manager operations |

### Secure Score Example

```
Your Secure Score: 72/100

Recommendations:
├── 🔴 Enable MFA for all admin accounts (+5 points)
├── 🟡 Encrypt VM disks (+3 points)
├── 🟡 Enable Just-In-Time VM access (+4 points)
├── 🟢 Enable diagnostic logging (+2 points)
└── 🟢 Use Private Endpoints (+3 points)
```

---

## Azure Key Vault

### What is Key Vault?

A **secure store** for secrets, encryption keys, and certificates.

> 💡 **Key Vault = A digital safe** for your passwords, API keys, and certificates.

### What Can You Store?

| Type | Example |
|------|---------|
| **Secrets** | Database passwords, API keys, connection strings |
| **Keys** | Encryption keys (RSA, EC) |
| **Certificates** | SSL/TLS certificates |

### Key Features

- **Hardware Security Module (HSM)** backed keys (Premium tier)
- **Access policies** or **RBAC** for fine-grained access
- **Soft delete** – recover accidentally deleted secrets
- **Purge protection** – prevent permanent deletion
- **Audit logging** – track who accessed what
- **Automatic certificate renewal**

### Example Usage

```bash
# Store a secret
az keyvault secret set --vault-name myVault --name "dbPassword" --value "P@ssw0rd123"

# Retrieve a secret
az keyvault secret show --vault-name myVault --name "dbPassword"
```

### Accessing Key Vault from Code

```python
# Python – Using Managed Identity
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

credential = DefaultAzureCredential()
client = SecretClient(vault_url="https://myVault.vault.azure.net", credential=credential)

secret = client.get_secret("dbPassword")
print(secret.value)
```

---

## Azure DDoS Protection

### What is DDoS Protection?

Protects your applications from **Distributed Denial of Service** attacks (overwhelming your app with fake traffic).

### Two Tiers

| Tier | Features | Cost |
|------|----------|------|
| **DDoS Network Protection** | Automatic detection & mitigation, custom policies, metrics & alerts | ~$2,944/month |
| **DDoS IP Protection** | Per-IP protection, basic features | ~$199/month per IP |

> 💡 All Azure resources get **basic DDoS infrastructure protection** for free.

---

## Azure Firewall (Security Perspective)

- **Centralized security** for your VNet
- **FQDN filtering** – control which websites resources can access
- **Threat intelligence** – block traffic from known malicious IPs
- **IDPS** (Intrusion Detection and Prevention) – Premium tier
- **TLS inspection** – inspect encrypted traffic

---

## Just-In-Time (JIT) VM Access

### What is JIT?

**Temporarily opens** VM management ports (RDP/SSH) only when you need them.

> 💡 **JIT = Ports are locked by default. Open them only when you need access, and they auto-close.**

### How It Works

```
Default: Port 3389 (RDP) → BLOCKED
  ↓
Admin requests access → Approved → Port opens for 3 hours
  ↓
After 3 hours → Port auto-locks again
```

- Reduces attack surface (ports aren't open 24/7)
- Requires **Defender for Servers** plan

---

## Azure Sentinel (Microsoft Sentinel)

### What is Sentinel?

A **cloud-native SIEM and SOAR** solution.

- **SIEM** = Security Information and Event Management (collect & analyze security data)
- **SOAR** = Security Orchestration, Automated Response (automate responses)

> 💡 **Sentinel = Your cloud security operations center.** It collects security logs, detects threats, and can automatically respond.

### Key Features

| Feature | What It Does |
|---------|-------------|
| **Data Connectors** | Collect data from Azure, M365, AWS, firewalls, etc. |
| **Analytics Rules** | Detect threats using built-in or custom rules |
| **Incidents** | Group related alerts into incidents |
| **Workbooks** | Visualize security data |
| **Playbooks** | Automated responses using Logic Apps |
| **Hunting** | Proactively search for threats |
| **UEBA** | User & Entity Behavior Analytics |

### How Sentinel Works

```
Data Sources → Data Connectors → Sentinel Workspace
                                      ↓
                              Analytics Rules detect threats
                                      ↓
                              Incidents created
                                      ↓
                              Playbooks auto-respond
                              (block IP, disable account, notify team)
```

---

## Network Security

| Feature | Purpose |
|---------|---------|
| **NSG** | Basic traffic filtering (Layer 3-4) |
| **Azure Firewall** | Advanced centralized firewall (Layer 3-7) |
| **WAF** | Protects web apps (SQL injection, XSS) |
| **DDoS Protection** | Prevents DDoS attacks |
| **Private Endpoints** | Access services via private IP |
| **Service Endpoints** | Route traffic via Azure backbone |

---

## Data Encryption

### Encryption at Rest

| Feature | What It Does |
|---------|-------------|
| **Storage Service Encryption (SSE)** | Encrypts all storage data (always on, AES-256) |
| **Azure Disk Encryption (ADE)** | Encrypts VM OS and data disks using BitLocker/DM-Crypt |
| **Transparent Data Encryption (TDE)** | Encrypts SQL databases (always on) |

### Encryption in Transit

- All Azure services support **HTTPS/TLS**
- Enforce **minimum TLS 1.2**
- Use **VPN** or **ExpressRoute** for on-prem connections

### Encryption Key Management

| Option | Who Manages Keys |
|--------|-----------------|
| **Microsoft-managed keys** | Microsoft (default, no setup needed) |
| **Customer-managed keys** | You (stored in Key Vault) |
| **Customer-provided keys** | You (provide at request time) |

---

## Azure Information Protection (AIP)

- **Classify and label** documents and emails
- Labels: Public, Internal, Confidential, Highly Confidential
- Can automatically **encrypt** and restrict access based on labels
- Works with Microsoft 365 apps

---

## Microsoft Defender for Identity

- Protects **Active Directory** (on-prem)
- Detects identity-based attacks (Pass-the-Hash, brute force)
- Monitors user behavior for anomalies

---

## Best Practices

1. ✅ Enable **Defender for Cloud** and improve your **Secure Score**
2. ✅ Store all secrets in **Azure Key Vault** (never in code or config files)
3. ✅ Enable **JIT VM Access** for all management ports
4. ✅ Use **Managed Identities** instead of service principal secrets
5. ✅ Enable **DDoS Protection** for public-facing applications
6. ✅ Use **WAF** (Web Application Firewall) for web apps
7. ✅ Encrypt data at rest and in transit
8. ✅ Deploy **Microsoft Sentinel** for centralized security monitoring
9. ✅ Follow the **principle of least privilege** for all access
10. ✅ Enable **audit logging** on all resources

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Defender for Cloud | Security posture management + threat protection |
| Key Vault | Secure store for secrets, keys, and certificates |
| DDoS Protection | Protects against DDoS attacks |
| JIT VM Access | Temporarily open management ports only when needed |
| Sentinel | Cloud SIEM/SOAR for threat detection and response |
| Disk Encryption | Encrypts VM disks |
| WAF | Protects web apps from common attacks |
| AIP | Classify, label, and protect documents |
