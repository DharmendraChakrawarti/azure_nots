# 💻 Azure Compute Services

## What is Azure Compute?

**In simple words:** Compute = the **processing power** to run your applications. It's the brain of your cloud setup.

---

## Azure Virtual Machines (VMs)

### What is a VM?

A VM is a **software-based computer** running inside Azure's data centers. You get full control over the OS, software, and configuration.

> 💡 **Think of a VM like renting a computer** in Microsoft's building. You control everything on it.

### When to Use VMs?

- You need **full control** over the OS
- Running software that needs a **specific OS or configuration**
- **Lift-and-shift** migration (moving existing servers to cloud)
- Running **custom applications** that need specific runtime

### VM Sizes (Series)

| Series | Purpose | Example Use |
|--------|---------|-------------|
| **B-series** | Burstable, low-cost | Dev/test, small websites |
| **D-series** | General purpose | Business apps, databases |
| **E-series** | Memory optimized | SAP, large databases |
| **F-series** | Compute optimized | Batch processing, gaming |
| **N-series** | GPU enabled | AI/ML, video rendering |
| **L-series** | Storage optimized | Big data, data warehousing |

### Creating a VM

```bash
# Azure CLI – Create a Linux VM
az vm create \
  --resource-group myRG \
  --name myVM \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys
```

### VM Pricing Options

| Option | Meaning | Savings |
|--------|---------|---------|
| **Pay-as-you-go** | Pay per hour/minute | 0% (base price) |
| **Reserved Instance** | Commit for 1 or 3 years | Up to **72%** savings |
| **Spot VMs** | Use unused capacity (can be evicted) | Up to **90%** savings |
| **Azure Hybrid Benefit** | Bring your existing Windows/SQL license | Up to **40%** savings |

---

## Availability Sets

### What is an Availability Set?

A way to **protect VMs from hardware failures** within a data center.

```
Availability Set
├── Fault Domain 0 (Rack 1)    ← VM1, VM3
├── Fault Domain 1 (Rack 2)    ← VM2, VM4
```

### Key Terms

| Term | Meaning |
|------|---------|
| **Fault Domain (FD)** | A group of VMs sharing the same power source and network switch (think: same server rack) |
| **Update Domain (UD)** | A group of VMs that can be rebooted together during maintenance |

> 💡 VMs in different fault domains = if one rack fails, others survive.

- Max **3 Fault Domains** and **20 Update Domains** per availability set
- **Free** – you only pay for the VMs

---

## Availability Zones

### What are Availability Zones?

**Physically separate data centers** within a region, each with independent power, cooling, and networking.

```
Region: East US
├── Zone 1 (Data Center A) ← VM1
├── Zone 2 (Data Center B) ← VM2
└── Zone 3 (Data Center C) ← VM3
```

- Provides **99.99% SLA** (vs 99.95% for availability sets)
- Protects against **entire data center failures**

### Availability Set vs Availability Zone

| Feature | Availability Set | Availability Zone |
|---------|-----------------|------------------|
| Protection | Rack-level failure | Data center failure |
| SLA | 99.95% | 99.99% |
| Location | Same data center | Different data centers |
| Cost | Free | May have inter-zone data transfer cost |

---

## Virtual Machine Scale Sets (VMSS)

### What is VMSS?

A group of **identical VMs** that can **automatically scale** based on demand.

> 💡 **Think of VMSS like a restaurant** – busy time → add more tables (VMs). Quiet time → remove tables.

### Key Features

- **Auto-scaling:** Increase/decrease VMs based on CPU, memory, schedule, or custom metrics
- **Load balanced:** Traffic is distributed across all VMs
- **Up to 1,000 VMs** in a scale set
- **Same image:** All VMs run the same OS and software

```bash
# Create a scale set
az vmss create \
  --resource-group myRG \
  --name myScaleSet \
  --image Ubuntu2204 \
  --instance-count 2 \
  --vm-sku Standard_B2s \
  --upgrade-policy-mode automatic
```

### Scaling Rules Example

```
IF average CPU > 75% for 10 minutes → Add 2 VMs (max 10)
IF average CPU < 25% for 10 minutes → Remove 1 VM (min 2)
```

---

## Azure App Service

### What is App Service?

A **fully managed platform** (PaaS) to host web apps, APIs, and mobile backends **without managing servers**.

> 💡 **Just upload your code – Azure handles everything else** (OS, patching, scaling).

### Supported Languages

- .NET, .NET Core, Java, Python, Node.js, PHP, Ruby, Go

### App Service Plans (Pricing Tiers)

| Tier | Features | Use Case |
|------|----------|----------|
| **Free (F1)** | 1 GB disk, shared compute | Testing |
| **Basic (B1-B3)** | Custom domains, manual scale | Dev/test |
| **Standard (S1-S3)** | Auto-scale, slots, backup | Production |
| **Premium (P1-P3)** | Better performance, more slots | High-traffic apps |
| **Isolated (I1-I3)** | Dedicated environment (ASE) | Enterprise, compliance |

### Deployment Slots

- Create a **staging slot** to test changes before going live
- **Swap** staging ↔ production with **zero downtime**

```
Production Slot  ←→  Staging Slot
(live traffic)       (test your changes here)
        SWAP (instant, zero downtime)
```

---

## Azure Container Instances (ACI)

### What is ACI?

The **fastest and simplest** way to run a container in Azure. No VMs to manage, no orchestration needed.

> 💡 **ACI = Run a single container quickly.** For complex apps, use AKS instead.

```bash
# Run a container
az container create \
  --resource-group myRG \
  --name mycontainer \
  --image nginx \
  --ports 80 \
  --dns-name-label myapp
```

### ACI vs AKS

| Feature | ACI | AKS |
|---------|-----|-----|
| Complexity | Simple, single containers | Complex, multi-container apps |
| Orchestration | None | Kubernetes |
| Scaling | Manual | Auto-scaling |
| Use case | Quick jobs, testing | Production microservices |

---

## Azure Batch

- Run **large-scale parallel** computing jobs
- Automatically manages a pool of VMs
- Use case: Video rendering, financial simulations, scientific modeling

---

## Azure Functions (Serverless Compute)

Quick overview (detailed notes in Azure-Serverless folder):

- **Event-driven** – runs code only when triggered
- **No servers to manage** – fully serverless
- **Pay per execution** – no charge when not running
- Supports C#, JavaScript, Python, Java, PowerShell

---

## Comparing Azure Compute Options

| Service | Type | Control | Scaling | Best For |
|---------|------|---------|---------|----------|
| **VMs** | IaaS | Full OS control | Manual / VMSS | Legacy apps, full control needs |
| **App Service** | PaaS | Code-level only | Auto-scale | Web apps, APIs |
| **ACI** | CaaS | Container-level | Per container | Quick container jobs |
| **AKS** | CaaS | Kubernetes | Auto-scale | Microservices at scale |
| **Functions** | Serverless | Code only | Auto (event-driven) | Event processing, automation |
| **Batch** | HPC | Job-level | Pool of VMs | Parallel/batch processing |

---

## VM Extensions

- **Small programs** that run on VMs after deployment
- Used for configuration, monitoring, security

| Extension | Purpose |
|-----------|---------|
| Custom Script Extension | Run scripts on VM |
| Azure Monitor Agent | Send metrics/logs to Azure Monitor |
| Desired State Configuration | Ensure VM stays in a specific state |
| Azure Disk Encryption | Encrypt VM disks |

---

## Best Practices

1. ✅ Use **VMSS** instead of individual VMs for scalable workloads
2. ✅ Use **Availability Zones** for high availability (99.99% SLA)
3. ✅ Use **Reserved Instances** for predictable workloads (save up to 72%)
4. ✅ **Right-size VMs** – don't over-provision (use Azure Advisor recommendations)
5. ✅ Use **App Service** for web apps (avoid managing VMs when possible)
6. ✅ Use **Spot VMs** for batch/test workloads that can be interrupted
7. ✅ Enable **Azure Backup** for all production VMs
8. ✅ Use **Managed Disks** – Azure handles storage reliability

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Virtual Machine | Full-control cloud server (IaaS) |
| Availability Set | Protects from rack-level failures |
| Availability Zone | Protects from data center failures |
| VMSS | Auto-scaling group of identical VMs |
| App Service | Managed platform for web apps (PaaS) |
| ACI | Quick single-container hosting |
| Functions | Run code on events (serverless) |
| Batch | Large-scale parallel computing |
