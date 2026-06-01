# 🌐 Azure Networking Interview Q&A

### Q1: What is a VNet and why do we need it?
**A:** A Virtual Network is your **private, isolated network** in Azure. Resources in a VNet can communicate with each other by default. You need VNets for network isolation, security (NSGs), and connecting to on-premises networks.

---

### Q2: Can a VNet span multiple regions?
**A:** **No.** A VNet exists in a **single region** and a **single subscription**. To connect VNets across regions, use **Global VNet Peering**.

---

### Q3: How many IPs does Azure reserve in each subnet?
**A:** Azure reserves **5 IPs** per subnet:
- x.x.x.0 – Network address
- x.x.x.1 – Default gateway
- x.x.x.2, x.x.x.3 – Azure DNS
- x.x.x.255 – Broadcast

So a /24 subnet (256 IPs) gives you **251 usable IPs**.

---

### Q4: What is VNet Peering and is it transitive?
**A:** VNet Peering connects two VNets privately over Microsoft's backbone. It is **NOT transitive** – if A↔B and B↔C, A cannot reach C unless you explicitly peer A↔C or use a gateway.

---

### Q5: NSG vs Azure Firewall – when to use which?
**A:**
- **NSG:** Free, Layer 3-4, basic IP/port filtering. Use for **subnet and NIC-level** traffic control
- **Azure Firewall:** Paid, Layer 3-7, FQDN filtering, threat intelligence, IDPS. Use for **centralized enterprise** security

Use NSGs as first line of defense, Azure Firewall for advanced centralized control.

---

### Q6: How do NSG rules get evaluated?
**A:** Rules are evaluated by **priority** (lower number = higher priority). First matching rule wins. If both subnet NSG and NIC NSG exist, inbound traffic passes subnet NSG first, then NIC NSG. Outbound is reversed.

---

### Q7: What is the difference between Service Endpoint and Private Endpoint?
**A:**
| Feature | Service Endpoint | Private Endpoint |
|---------|-----------------|-----------------|
| Service IP | Public IP remains | Gets a private IP in your VNet |
| On-prem access | ❌ | ✅ (via VPN/ExpressRoute) |
| Cost | Free | Paid |
| DNS | No changes | Requires DNS configuration |
| Security | Better (Azure backbone) | Best (private IP) |

---

### Q8: VPN Gateway vs ExpressRoute?
**A:**
- **VPN Gateway:** Encrypted tunnel over **public internet**. Up to 10 Gbps. Cheaper. Good for small/medium workloads
- **ExpressRoute:** **Private, dedicated connection**. Up to 100 Gbps. Consistent latency. More expensive. For enterprise, large data transfers, compliance needs

---

### Q9: What is Azure Bastion?
**A:** A managed service for **secure RDP/SSH** access to VMs without public IPs. Connects through the browser via Azure Portal. No need to expose management ports to the internet.

---

### Q10: Load Balancer vs Application Gateway vs Front Door vs Traffic Manager?
**A:**
| Service | Layer | Scope | Use Case |
|---------|-------|-------|----------|
| **Load Balancer** | L4 | Regional | TCP/UDP distribution |
| **Application Gateway** | L7 | Regional | HTTP routing, WAF, SSL |
| **Front Door** | L7 | Global | Global web app routing + CDN |
| **Traffic Manager** | DNS | Global | DNS-based routing |

---

### Q11: What is UDR (User-Defined Routes)?
**A:** Custom routes that override Azure's **default system routes**. Used to:
- Force traffic through an **Azure Firewall** or **NVA**
- Direct traffic between subnets through specific paths
- Override default internet routing

---

### Q12: How does DNS resolution work in Azure?
**A:**
- **Default:** Azure-provided DNS (168.63.129.16), resolves Azure hostnames
- **Azure DNS Zones:** Host your public domain (e.g., myapp.com)
- **Private DNS Zones:** Name resolution within VNets (e.g., vm1.internal.myapp.com)
- **Custom DNS:** Point VNet to your own DNS server

---

### Q13: What is Network Watcher and what tools does it provide?
**A:** Azure's network diagnostic service:
- **IP Flow Verify:** Check if traffic is allowed/denied by NSG
- **Next Hop:** See routing path
- **Connection Troubleshoot:** Test connectivity
- **NSG Flow Logs:** Log all NSG traffic
- **Packet Capture:** Capture network packets
- **Topology:** Visual network map

---

### Q14: How do you troubleshoot connectivity issues between two VMs?
**A:**
1. Check **NSG rules** (both subnet and NIC level) using IP Flow Verify
2. Check **routing** using Next Hop
3. Verify **VNet peering** is connected and configured correctly
4. Check **Azure Firewall** rules if traffic flows through it
5. Use **Connection Troubleshoot** in Network Watcher
6. Check if VMs are **running** and network interfaces are healthy
7. Check **DNS resolution** if using hostnames

---

### Q15: What is Azure Private Link?
**A:** Private Link enables you to access Azure PaaS services (Storage, SQL, Cosmos DB) over a **Private Endpoint** in your VNet. The service gets a private IP, and traffic never goes over the internet. It also works with your own services hosted behind a Standard Load Balancer.
