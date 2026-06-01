# 🛡️ Azure Security Interview Q&A

### Q1: What is the Shared Responsibility Model?
**A:** Security is shared between Microsoft and the customer. Microsoft handles physical infrastructure. You always handle data, identity, and endpoints. The split varies by service model (IaaS > PaaS > SaaS = more Microsoft responsibility).

---

### Q2: What is Microsoft Defender for Cloud?
**A:** A unified security management system that provides:
- **Secure Score** (0-100%) showing security posture
- **Recommendations** to fix vulnerabilities
- **Threat detection** for Azure resources
- **Regulatory compliance** dashboards (ISO, SOC, PCI-DSS)

---

### Q3: What is Azure Key Vault and what can you store in it?
**A:** A secure store for:
- **Secrets:** Passwords, API keys, connection strings
- **Keys:** Encryption keys (software or HSM-backed)
- **Certificates:** SSL/TLS certificates

Access controlled via RBAC or access policies. Supports audit logging and soft delete.

---

### Q4: What is the difference between encryption at rest and in transit?
**A:**
- **At rest:** Data stored on disk is encrypted (AES-256). Always on for Storage (SSE), VMs (ADE), SQL (TDE)
- **In transit:** Data moving over network is encrypted (TLS/HTTPS). Enforced for all Azure services

---

### Q5: What is Managed Identity and why is it important?
**A:** Managed Identity provides **automatic credentials** for Azure resources to authenticate to other services **without storing passwords in code**. Types:
- **System-assigned:** Tied to one resource, deleted with it
- **User-assigned:** Independent, can be shared across resources

Eliminates the biggest security risk: hardcoded credentials.

---

### Q6: What is Conditional Access?
**A:** **If-then rules** for Azure AD sign-in:
- IF user is admin → THEN require MFA
- IF device is unmanaged → THEN block access
- IF location is unknown → THEN require MFA
Requires Azure AD P1/P2 license.

---

### Q7: What is PIM (Privileged Identity Management)?
**A:** PIM provides **just-in-time, temporary** admin access:
- Users have "eligible" roles (not active)
- Must request activation (with justification)
- Access is time-limited (e.g., 4 hours)
- Can require approval
- Reduces the risk of standing admin privileges
Requires Azure AD P2 license.

---

### Q8: What is JIT (Just-In-Time) VM Access?
**A:** JIT keeps VM management ports (RDP/SSH) **closed by default**. When you need access, you request it. The port opens temporarily (e.g., 3 hours) and auto-closes. Reduces exposure to brute-force attacks.

---

### Q9: What is Microsoft Sentinel?
**A:** A cloud-native **SIEM** (collect & analyze security data) + **SOAR** (automated response):
- **Data connectors:** Ingest logs from Azure, M365, AWS, third-party
- **Analytics rules:** Detect threats
- **Incidents:** Group alerts for investigation
- **Playbooks:** Automated responses using Logic Apps

---

### Q10: How do you secure a web application in Azure?
**A:**
1. **WAF** (Web Application Firewall) on Application Gateway or Front Door
2. **Azure AD** authentication
3. **HTTPS only** with TLS 1.2+
4. **Private Endpoints** for backend services
5. **Key Vault** for secrets
6. **Managed Identity** for service-to-service auth
7. **DDoS Protection** for public endpoints
8. **Application Insights** for monitoring anomalies
9. **Defender for App Service** for threat detection

---

### Q11: What is the principle of least privilege?
**A:** Give users and services the **minimum permissions** they need to do their job. Nothing more.
- Use **Reader** role if they only need to view
- Use **specific** roles (e.g., "Storage Blob Data Reader") instead of broad roles
- Use **PIM** for admin access (temporary, not permanent)
- Review access regularly with **Access Reviews**

---

### Q12: How do you handle DDoS attacks in Azure?
**A:**
- **Basic DDoS Protection:** Always on, free, protects Azure infrastructure
- **DDoS Network Protection:** Advanced, per-VNet, custom policies, attack analytics
- Combine with **WAF** for Layer 7 protection
- Use **Azure Front Door** for global DDoS protection at the edge

---

### Q13: What are Network Security Groups (NSG) Flow Logs?
**A:** Logs that record **all traffic** flowing through NSGs. Shows allowed/denied traffic, source/destination IPs and ports. Stored in Storage Account. Analyzed with **Traffic Analytics** in Log Analytics.

---

### Q14: How do you implement zero trust in Azure?
**A:** Zero Trust = "Never trust, always verify":
1. **Verify explicitly:** MFA, Conditional Access for every access
2. **Least privilege:** RBAC, PIM, JIT
3. **Assume breach:** Network segmentation, encryption, Sentinel
4. **Micro-segmentation:** NSGs, Azure Firewall, Private Endpoints
5. **Continuous monitoring:** Defender for Cloud, Sentinel, Log Analytics

---

### Q15: What is Azure Disk Encryption (ADE)?
**A:** Encrypts VM OS and data disks:
- **Windows:** Uses BitLocker
- **Linux:** Uses DM-Crypt
- Keys stored in **Azure Key Vault**
- Transparent to VM workloads
- Alternative: **Server-Side Encryption (SSE)** with customer-managed keys
