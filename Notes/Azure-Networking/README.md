# 🌐 Azure Networking

## What is Azure Networking?

**In simple words:** Networking in Azure is about **connecting your resources** together and controlling how traffic flows in and out.

> 💡 Think of it like roads and highways connecting buildings (your resources) in a city (Azure).

---

## Virtual Network (VNet)

### What is a VNet?

A VNet is your **private network in Azure**. It's an isolated network where your resources (VMs, databases, etc.) can communicate securely.

> 💡 **VNet = Your own private neighborhood in Azure.** Only your resources can talk to each other here.

### Key Facts

- VNets exist within a **single region** (can't span regions)
- VNets exist within a **single subscription**
- **Free** to create (you pay for resources inside it)
- Uses **private IP addresses** by default
- Can have **multiple subnets**

### Address Space

```
VNet: 10.0.0.0/16 (65,536 addresses)
├── Subnet-Web:    10.0.1.0/24 (256 addresses)
├── Subnet-App:    10.0.2.0/24 (256 addresses)
└── Subnet-DB:     10.0.3.0/24 (256 addresses)
```

> ⚠️ Azure **reserves 5 IPs** in each subnet (first 4 + last 1), so a /24 gives you 251 usable IPs.

---

## Subnets

### What is a Subnet?

A subnet is a **section within a VNet** that groups resources together.

- Helps **organize** resources logically
- Allows **different security rules** per subnet (via NSGs)
- Resources in the same VNet can communicate across subnets **by default**

### Special Subnets

| Subnet | Purpose |
|--------|---------|
| **GatewaySubnet** | Required for VPN Gateway or ExpressRoute |
| **AzureBastionSubnet** | Required for Azure Bastion |
| **AzureFirewallSubnet** | Required for Azure Firewall |

---

## Network Security Groups (NSG)

### What is an NSG?

An NSG is a **firewall** that filters traffic using rules. It acts like a security guard at the door.

> 💡 **NSG = A list of "allow" and "deny" rules** for incoming and outgoing traffic.

### NSG Rules

Each rule has:
- **Priority** (100–4096, lower number = higher priority)
- **Source** (IP, service tag, or ASG)
- **Destination** (IP, service tag, or ASG)
- **Port** (e.g., 80, 443, 3389)
- **Protocol** (TCP, UDP, ICMP, Any)
- **Action** (Allow or Deny)

### Default Rules (Can't Delete)

| Rule | Direction | Action |
|------|-----------|--------|
| AllowVNetInBound | Inbound | Allow VNet ↔ VNet |
| AllowAzureLoadBalancerInBound | Inbound | Allow health probes |
| DenyAllInBound | Inbound | Deny everything else |
| AllowVNetOutBound | Outbound | Allow VNet ↔ VNet |
| AllowInternetOutBound | Outbound | Allow outbound internet |
| DenyAllOutBound | Outbound | Deny everything else |

### NSG Association

NSGs can be attached to:
- **Subnet** (applies to ALL resources in the subnet)
- **Network Interface (NIC)** (applies to a specific VM)

> ⚠️ If both subnet NSG and NIC NSG exist, traffic must pass through **BOTH**.

```
Internet → Subnet NSG → NIC NSG → VM
```

---

## Azure Firewall

### What is Azure Firewall?

A **managed, cloud-based firewall** service. More powerful than NSGs.

### NSG vs Azure Firewall

| Feature | NSG | Azure Firewall |
|---------|-----|---------------|
| Layer | Layer 3-4 (IP, port) | Layer 3-7 (IP, port, URL, FQDN) |
| Cost | Free | Paid (~$1.25/hr) |
| Intelligence | Basic rules | Threat intelligence, IDPS |
| Logging | Flow logs | Full logging & analytics |
| Use case | Basic traffic filtering | Enterprise security |

---

## VNet Peering

### What is VNet Peering?

Connects **two VNets** so resources can talk to each other as if they're on the same network.

> 💡 **Peering = Building a bridge between two neighborhoods.**

### Types

| Type | Meaning |
|------|---------|
| **VNet Peering** | Between VNets in the **same region** |
| **Global VNet Peering** | Between VNets in **different regions** |

### Key Rules

- ✅ Traffic goes over **Microsoft's backbone** (private, fast, low latency)
- ✅ Works **across subscriptions and tenants**
- ❌ **Not transitive**: If VNet-A peers with VNet-B, and VNet-B peers with VNet-C, VNet-A **cannot** reach VNet-C (unless you also peer A↔C)
- ❌ **Address spaces cannot overlap**

```
VNet-A (10.0.0.0/16) ←→ VNet-B (10.1.0.0/16)  ✅ Peered
VNet-B (10.1.0.0/16) ←→ VNet-C (10.2.0.0/16)  ✅ Peered
VNet-A (10.0.0.0/16)  →  VNet-C (10.2.0.0/16)  ❌ NOT connected (not transitive)
```

---

## VPN Gateway

### What is VPN Gateway?

Connects your **on-premises network to Azure** over an encrypted tunnel through the public internet.

> 💡 **VPN = A secret tunnel between your office and Azure.**

### Types of VPN Connections

| Type | Connects | Use Case |
|------|----------|----------|
| **Site-to-Site (S2S)** | On-prem network ↔ Azure VNet | Office to Azure |
| **Point-to-Site (P2S)** | Single computer ↔ Azure VNet | Remote worker to Azure |
| **VNet-to-VNet** | Azure VNet ↔ Azure VNet | Between Azure regions |

### VPN Gateway SKUs

| SKU | Max Tunnels | Throughput |
|-----|-------------|-----------|
| Basic | 10 S2S | 100 Mbps |
| VpnGw1 | 30 S2S | 650 Mbps |
| VpnGw2 | 30 S2S | 1 Gbps |
| VpnGw3 | 30 S2S | 1.25 Gbps |
| VpnGw5 | 100 S2S | 10 Gbps |

> ⚠️ VPN Gateway requires a dedicated **GatewaySubnet** (minimum /27).

---

## ExpressRoute

### What is ExpressRoute?

A **private, dedicated connection** between your on-premises network and Azure. Does NOT go over the public internet.

> 💡 **ExpressRoute = A private highway between your office and Azure (no internet traffic).**

### VPN Gateway vs ExpressRoute

| Feature | VPN Gateway | ExpressRoute |
|---------|-------------|-------------|
| Connection | Over internet (encrypted) | Private dedicated line |
| Speed | Up to 10 Gbps | Up to 100 Gbps |
| Latency | Variable | Consistent, low |
| Cost | Lower | Higher |
| Use case | Small/medium workloads | Enterprise, large data |
| Redundancy | Active-passive or active-active | Built-in redundancy |

---

## Azure Load Balancer

### What is Load Balancer?

Distributes incoming traffic across multiple VMs so no single VM is overwhelmed.

> 💡 **Load Balancer = A traffic cop** directing cars (requests) to different lanes (VMs).

### Types

| Type | Layer | Scope |
|------|-------|-------|
| **Public Load Balancer** | Layer 4 | Internet to VMs |
| **Internal Load Balancer** | Layer 4 | VNet internal traffic |

### SKUs

| Feature | Basic | Standard |
|---------|-------|----------|
| Backend pool size | Up to 300 | Up to 1,000 |
| Health probes | TCP, HTTP | TCP, HTTP, HTTPS |
| Availability Zones | ❌ | ✅ |
| SLA | None | 99.99% |
| Security | Open by default | Secure by default (needs NSG) |

---

## Azure Application Gateway

### What is Application Gateway?

A **Layer 7 (HTTP/HTTPS) load balancer** with advanced features like URL-based routing, SSL termination, and Web Application Firewall (WAF).

> 💡 **Application Gateway understands web traffic** (URLs, headers, cookies) unlike the basic Load Balancer.

### Key Features

- **URL-based routing:** `/images/*` → Image servers, `/api/*` → API servers
- **SSL termination:** Handles HTTPS decryption so your VMs don't have to
- **Web Application Firewall (WAF):** Protects against SQL injection, XSS, etc.
- **Cookie-based session affinity:** Same user goes to same backend
- **Auto-scaling**

### Load Balancer vs Application Gateway

| Feature | Load Balancer | Application Gateway |
|---------|--------------|-------------------|
| Layer | Layer 4 (TCP/UDP) | Layer 7 (HTTP/HTTPS) |
| Routing | IP + port | URL path, host header, cookies |
| SSL | ❌ | ✅ SSL termination |
| WAF | ❌ | ✅ Web Application Firewall |
| Use case | Any TCP/UDP traffic | Web applications |

---

## Azure Front Door

- **Global load balancer** for web applications
- Works at the **edge** (Microsoft's global network)
- Features: SSL, WAF, caching, URL-based routing, failover
- Use case: Global apps needing low latency worldwide

---

## Azure Traffic Manager

- **DNS-based** global traffic routing
- Routes users to the **closest or healthiest** endpoint
- Works at the DNS level (not Layer 4 or Layer 7)
- Routing methods: Priority, Weighted, Performance, Geographic

---

## Azure DNS

- Host your **DNS zones** on Azure
- Supports **public DNS** (e.g., myapp.com → IP address)
- Supports **private DNS zones** (name resolution within VNets)
- **100% SLA** availability guarantee

---

## Azure Bastion

### What is Azure Bastion?

A **managed service** for secure RDP/SSH access to VMs **without exposing public IPs**.

> 💡 **Bastion = A secure gateway** to connect to your VMs through the Azure Portal browser (no public IP needed on VMs).

### How It Works

```
You (Browser) → Azure Portal → Azure Bastion → VM (private IP only)
```

- No need to open port 3389 (RDP) or 22 (SSH) to the internet
- Connection happens over **SSL** in the browser
- VMs don't need a **public IP address**

---

## Network Watcher

Azure's **network diagnostic toolkit**:

| Tool | Purpose |
|------|---------|
| **IP Flow Verify** | Check if traffic is allowed/denied by NSG |
| **Next Hop** | See where traffic goes next |
| **Connection Troubleshoot** | Test connectivity between resources |
| **NSG Flow Logs** | Log all traffic through NSGs |
| **Packet Capture** | Capture network packets on a VM |
| **Topology** | Visual map of your network |

---

## Private Endpoints & Service Endpoints

### Service Endpoint
- Extends VNet identity to Azure services
- Traffic stays on **Azure backbone** (not internet)
- The service still has a **public IP**

### Private Endpoint
- Brings the Azure service **into your VNet** with a private IP
- The service gets a **private IP address**
- More secure than service endpoints

| Feature | Service Endpoint | Private Endpoint |
|---------|-----------------|-----------------|
| IP | Service keeps public IP | Service gets private IP |
| Access from on-prem | ❌ | ✅ (via VPN/ExpressRoute) |
| DNS changes needed | ❌ | ✅ |
| Cost | Free | Paid |

---

## Best Practices

1. ✅ Use **NSGs** on every subnet (deny-by-default)
2. ✅ Use **Azure Bastion** instead of public IPs for VM access
3. ✅ Use **Private Endpoints** for Azure PaaS services
4. ✅ Plan **IP address space** carefully to avoid overlaps
5. ✅ Use **VNet Peering** instead of VPN for Azure-to-Azure connectivity
6. ✅ Enable **NSG Flow Logs** for troubleshooting and auditing
7. ✅ Use **Application Gateway + WAF** for web applications
8. ✅ Use **Azure Firewall** for centralized network security

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| VNet | Your private network in Azure |
| Subnet | A section within a VNet |
| NSG | Firewall rules for traffic filtering |
| VNet Peering | Connect two VNets privately |
| VPN Gateway | Encrypted tunnel from on-prem to Azure |
| ExpressRoute | Private dedicated connection to Azure |
| Load Balancer | Distribute traffic across VMs (Layer 4) |
| Application Gateway | Web traffic load balancer (Layer 7) + WAF |
| Bastion | Secure RDP/SSH without public IPs |
| Private Endpoint | Access Azure services via private IP |
