# 📦 Azure Storage

## What is Azure Storage?

**In simple words:** Azure Storage is a place to **store your data in the cloud** – files, blobs, queues, tables, and disks. It's highly available, secure, and massively scalable.

> 💡 Think of Azure Storage as a **giant, secure locker room** in the cloud where you can store anything.

---

## Storage Account

### What is a Storage Account?

A **container** that holds all your Azure Storage services (blobs, files, queues, tables).

- Every storage resource must be inside a **storage account**
- Storage account name must be **globally unique** (3-24 characters, lowercase + numbers only)
- Accessible via a **unique URL**: `https://<account-name>.blob.core.windows.net`

### Storage Account Types

| Type | Supports | Use Case |
|------|----------|----------|
| **Standard general-purpose v2** | Blob, File, Queue, Table, Disk | Most scenarios (recommended) |
| **Premium Block Blobs** | Block blobs only | High-performance, low latency |
| **Premium File Shares** | Azure Files only | Enterprise file shares |
| **Premium Page Blobs** | Page blobs only | VM disks |

---

## Azure Blob Storage

### What is Blob Storage?

**Blob** = **B**inary **L**arge **OB**ject. It stores **unstructured data** like images, videos, documents, backups, logs.

> 💡 **Blob Storage = A massive folder in the cloud** where you can dump any type of file.

### Blob Hierarchy

```
Storage Account
└── Container (like a folder)
    ├── Blob1.jpg
    ├── Blob2.pdf
    └── Folder1/Blob3.mp4  (virtual folder via prefix)
```

### Types of Blobs

| Type | Use Case | Example |
|------|----------|---------|
| **Block Blob** | Files, images, videos, documents | Upload a photo, store a backup |
| **Append Blob** | Log files (append-only writes) | Application logs, audit logs |
| **Page Blob** | Random read/write (fixed-size) | VM disks (VHD files) |

### Access Tiers

| Tier | When to Use | Storage Cost | Access Cost |
|------|-------------|-------------|-------------|
| **Hot** | Frequently accessed data | Highest | Lowest |
| **Cool** | Infrequently accessed (30+ days) | Lower | Higher |
| **Cold** | Rarely accessed (90+ days) | Even lower | Even higher |
| **Archive** | Rarely accessed (180+ days) | Cheapest | Most expensive + rehydration delay |

> 💡 **Rule of thumb:** More you access = use Hot. Rarely access = use Cool/Archive.

> ⚠️ **Archive tier**: Data is offline. To access it, you must **rehydrate** first (can take up to 15 hours).

### Lifecycle Management

Automatically **move or delete** blobs based on age:

```
Day 0:   Created → Hot tier
Day 30:  Auto-move → Cool tier
Day 90:  Auto-move → Cold tier
Day 180: Auto-move → Archive tier
Day 365: Auto-delete
```

---

## Azure Files

### What is Azure Files?

**Fully managed file shares** in the cloud, accessible via **SMB** or **NFS** protocols.

> 💡 **Azure Files = A shared network drive in the cloud.** You can mount it on Windows, Linux, or Mac just like a regular network drive.

### Key Features

- Access via **SMB 3.0** (Windows/Linux/Mac) or **NFS 4.1** (Linux)
- Can be mounted on **on-premises machines** via VPN/ExpressRoute
- **Azure File Sync** – sync Azure Files with on-premises Windows servers
- Supports **snapshots** for point-in-time recovery

### Use Cases

- Replace or extend on-premises file servers
- **Lift and shift** applications that need shared storage
- **Azure File Sync** for hybrid file sharing

---

## Azure Queue Storage

### What is Queue Storage?

A **message queue** for communication between applications.

> 💡 **Queue = A to-do list for your applications.** App A adds tasks, App B picks them up.

```
Producer (App A) → [Queue: msg1, msg2, msg3] → Consumer (App B)
```

- Each message can be up to **64 KB**
- Queue can hold **millions of messages**
- Great for **decoupling** applications

---

## Azure Table Storage

### What is Table Storage?

A **NoSQL key-value store** for semi-structured data.

- Stores **structured, non-relational data**
- Schema-less (each row can have different columns)
- Accessed via **PartitionKey + RowKey**
- Great for large datasets that don't need complex queries

> 💡 For more advanced features, consider **Azure Cosmos DB Table API** instead.

---

## Azure Disk Storage (Managed Disks)

### What are Managed Disks?

**Virtual hard drives** for Azure VMs. Azure manages the underlying storage for you.

### Disk Types

| Disk Type | IOPS (max) | Throughput | Use Case |
|-----------|-----------|------------|----------|
| **Standard HDD** | 500 | 60 MB/s | Dev/test, backups |
| **Standard SSD** | 6,000 | 750 MB/s | Web servers, light workloads |
| **Premium SSD** | 20,000 | 900 MB/s | Production, databases |
| **Ultra Disk** | 160,000 | 4,000 MB/s | SAP HANA, high-performance DBs |

---

## Storage Redundancy

### How Does Azure Keep Your Data Safe?

Azure stores **multiple copies** of your data to protect against failures.

| Redundancy | Copies | Protection | Durability |
|-----------|--------|------------|-----------|
| **LRS** (Locally Redundant) | 3 copies in same data center | Hardware failure | 99.999999999% (11 nines) |
| **ZRS** (Zone Redundant) | 3 copies across 3 zones | Zone/data center failure | 99.9999999999% (12 nines) |
| **GRS** (Geo Redundant) | 6 copies (3 local + 3 in paired region) | Regional failure | 99.99999999999999% (16 nines) |
| **RA-GRS** (Read-Access GRS) | Same as GRS + read access to secondary | Regional failure + read from secondary | 99.99999999999999% (16 nines) |
| **GZRS** (Geo-Zone Redundant) | 3 zones + 3 in paired region | Zone + regional failure | 99.99999999999999% (16 nines) |
| **RA-GZRS** | Same as GZRS + read access to secondary | Best protection | 99.99999999999999% (16 nines) |

```
LRS:    [Copy1, Copy2, Copy3] ← Same data center
ZRS:    [Zone1: Copy1] [Zone2: Copy2] [Zone3: Copy3]
GRS:    [Region1: Copy1,2,3] ←→ [Region2: Copy4,5,6]
```

> 💡 **For production:** Use at least **ZRS**. For critical data, use **GRS/RA-GRS**.

---

## Storage Security

### Access Keys
- Each storage account has **2 access keys**
- Full access to everything in the account
- Rotate regularly, use Key Vault to store them

### Shared Access Signatures (SAS)

A **temporary, limited-access token** for your storage.

| Type | Scope |
|------|-------|
| **Account SAS** | Access to one or more storage services |
| **Service SAS** | Access to one specific service (blob, file, etc.) |
| **User Delegation SAS** | Secured with Azure AD credentials (most secure) |

```
# SAS URL example
https://mystorage.blob.core.windows.net/photos/cat.jpg?sv=2021-06-08&st=2024-01-01&se=2024-01-02&sp=r&sig=xxxx
```

### Other Security Features

| Feature | Description |
|---------|-------------|
| **Encryption at rest** | All data encrypted with 256-bit AES (always on) |
| **Encryption in transit** | HTTPS enforced |
| **Azure AD authentication** | RBAC-based access to blobs and queues |
| **Firewall rules** | Restrict access to specific IPs or VNets |
| **Soft delete** | Recover deleted blobs/files for X days |
| **Versioning** | Keep previous versions of blobs |
| **Immutable storage** | WORM (Write Once Read Many) for compliance |

---

## AzCopy, Storage Explorer, and Azure Import/Export

| Tool | What It Does | Use Case |
|------|-------------|----------|
| **AzCopy** | Command-line tool to copy data to/from storage | Large file transfers, scripting |
| **Storage Explorer** | Desktop GUI for managing storage | Visual browsing, upload/download |
| **Azure Import/Export** | Ship physical hard drives to Azure | Massive datasets (TBs of data) |
| **Azure Data Box** | Microsoft ships you a device, you load data, send back | 40TB – 1PB transfers |

---

## Best Practices

1. ✅ Use **RA-GRS** or **RA-GZRS** for mission-critical data
2. ✅ Enable **soft delete** and **versioning** for accidental deletion recovery
3. ✅ Set up **lifecycle management** to auto-move data to cheaper tiers
4. ✅ Use **SAS tokens** instead of sharing access keys
5. ✅ Store access keys in **Azure Key Vault**
6. ✅ Enable **firewall rules** to restrict public access
7. ✅ Use **Private Endpoints** for secure access from VNets
8. ✅ Use **Azure AD authentication** (RBAC) over access keys when possible

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Blob Storage | Store unstructured data (images, files, backups) |
| Access Tiers | Hot/Cool/Cold/Archive – based on access frequency |
| Azure Files | Cloud file shares (mount like network drive) |
| Queue Storage | Message queue for app-to-app communication |
| Table Storage | NoSQL key-value store |
| Managed Disks | Virtual hard drives for VMs |
| LRS/ZRS/GRS | Different levels of data redundancy |
| SAS | Temporary, limited-access token for storage |
