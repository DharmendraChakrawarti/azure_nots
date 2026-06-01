# 📦 Azure Storage Interview Q&A

### Q1: What types of storage does Azure offer?
**A:** Azure Storage includes:
- **Blob Storage:** Unstructured data (images, files, backups)
- **Azure Files:** Managed SMB/NFS file shares
- **Queue Storage:** Message queues for app communication
- **Table Storage:** NoSQL key-value store
- **Disk Storage:** Managed disks for VMs

---

### Q2: What is the difference between Block Blob, Append Blob, and Page Blob?
**A:**
- **Block Blob:** General files (images, videos, documents). Uploaded in blocks
- **Append Blob:** Optimized for append operations (log files, audit trails)
- **Page Blob:** Random read/write, fixed-size. Used for VM disks (VHD files)

---

### Q3: Explain the access tiers for Blob Storage.
**A:**
| Tier | Use Case | Storage Cost | Access Cost |
|------|----------|-------------|-------------|
| **Hot** | Frequently accessed | Highest | Lowest |
| **Cool** | Infrequently accessed (30+ days) | Lower | Higher |
| **Cold** | Rarely accessed (90+ days) | Even lower | Higher |
| **Archive** | Rarely accessed (180+ days) | Cheapest | Highest + rehydration delay |

---

### Q4: How does lifecycle management work?
**A:** Automated rules that move or delete blobs based on age:
- Day 30: Move from Hot → Cool
- Day 90: Move from Cool → Archive
- Day 365: Delete

Saves cost by automatically tiering data as it ages.

---

### Q5: What is the difference between LRS, ZRS, GRS, and RA-GRS?
**A:**
- **LRS:** 3 copies in one data center (hardware failure protection)
- **ZRS:** 3 copies across 3 zones (zone failure protection)
- **GRS:** 6 copies (3 local + 3 in paired region, region failure protection)
- **RA-GRS:** Same as GRS + read access to secondary region
- **GZRS:** 3 zones + 3 in paired region (best protection)

---

### Q6: How do you secure an Azure Storage account?
**A:**
1. Disable public access, use **Private Endpoints**
2. Enable **firewall rules** (allow specific IPs/VNets only)
3. Use **Azure AD authentication** (RBAC) instead of access keys
4. Use **SAS tokens** with short expiry for external access
5. Store access keys in **Key Vault**, rotate regularly
6. Enable **soft delete** and **versioning** for data protection
7. Enforce **HTTPS only** and **TLS 1.2**
8. Enable **immutable storage** for compliance (WORM)

---

### Q7: What is the difference between Azure Files and Blob Storage?
**A:**
| Feature | Azure Files | Blob Storage |
|---------|------------|-------------|
| Protocol | SMB/NFS | REST API |
| Mount as drive | ✅ | ❌ |
| Use case | File shares, lift-and-shift | Unstructured data, backups |
| Access | Network drive from any OS | Code/tools (SDKs, AzCopy) |
| Features | File Sync, snapshots | Tiers, lifecycle, versioning |

---

### Q8: What is AzCopy and when would you use it?
**A:** AzCopy is a **command-line tool** for fast data transfer to/from Azure Storage. Use it for:
- Bulk file uploads/downloads
- Copying between storage accounts
- Syncing directories
- Faster than Storage Explorer for large transfers
- Supports SAS tokens and Azure AD authentication

---

### Q9: What is Azure File Sync?
**A:** Syncs on-premises Windows file servers with Azure Files. Features:
- **Cloud tiering:** Move rarely accessed files to Azure, keep local pointers
- **Multi-site sync:** Sync multiple offices to one Azure Files share
- **Disaster recovery:** Files backed up in Azure
- Fast local access with cloud scalability

---

### Q10: How do you monitor Azure Storage?
**A:**
1. **Metrics:** Transactions, latency, availability, capacity
2. **Diagnostic logs:** Read/write/delete operations
3. **Azure Monitor alerts:** Alert on high latency or errors
4. **Storage Analytics:** Legacy logging and metrics
5. **Cost Management:** Track storage spending by tier

---

### Q11: What is immutable blob storage?
**A:** Write Once, Read Many (WORM) storage for compliance. Once written, data **cannot be modified or deleted** for a specified period. Used for regulatory compliance (financial records, healthcare data). Two policies:
- **Time-based retention:** Data protected for X days
- **Legal hold:** Data protected until hold is removed

---

### Q12: How do you handle large-scale data migration to Azure?
**A:**
| Data Size | Method |
|-----------|--------|
| < 10 GB | Azure Portal, AzCopy, Storage Explorer |
| 10 GB - 10 TB | AzCopy, Azure Data Factory |
| 10 TB - 100 TB | Azure Import/Export (ship hard drives) |
| 100 TB+ | Azure Data Box (Microsoft ships you a device) |
