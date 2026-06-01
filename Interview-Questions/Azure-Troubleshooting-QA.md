# 🔍 Azure Troubleshooting Interview Q&A

### Q1: A VM is not starting. How do you troubleshoot?
**A:**
1. Check **Activity Log** for deployment errors
2. Check **Boot diagnostics** (screenshot of VM console)
3. Review **Serial console** output for OS boot errors
4. Verify **subscription quota** isn't exceeded
5. Check if the **disk** is corrupted or attached correctly
6. Try **redeploy** (moves VM to a new host)
7. Check **Azure Service Health** for platform issues
8. If OS is corrupted → Attach disk to another VM for repair

---

### Q2: Users can't connect to a VM via RDP. What do you check?
**A:**
1. Is the VM **running**? (Check VM status)
2. Is **port 3389** open in the **NSG** (both subnet and NIC)?
3. Does the VM have a **public IP** or are you using **Bastion**?
4. Check **Windows Firewall** inside the VM
5. Is **JIT access** enabled? (Port might be blocked by default)
6. Use **Network Watcher → Connection Troubleshoot**
7. Try **Serial Console** to access VM if RDP is broken
8. **Reset RDP** configuration via Azure Portal

---

### Q3: An application deployed on App Service returns 500 errors. How do you debug?
**A:**
1. Check **Application Insights** for exception details and stack traces
2. Enable **Diagnostic logging** (application logs, detailed errors)
3. Use **Log Stream** for real-time log viewing
4. Check **App Service → Diagnose and Solve Problems** (built-in diagnostics)
5. Review **deployment logs** – did the last deployment break something?
6. Check **App Settings** – missing connection strings or environment variables?
7. Check **platform health** – is the App Service Plan healthy?
8. Use **Kudu console** (Advanced Tools) to inspect files and processes

---

### Q4: Network connectivity between two VMs in different VNets is not working. How do you fix it?
**A:**
1. Verify **VNet Peering** is configured and status is "Connected" on both sides
2. Check **NSG rules** on both VMs (subnet + NIC level)
3. Use **Network Watcher → IP Flow Verify** to check if traffic is allowed
4. Check if address spaces **overlap** (peering won't work with overlapping IPs)
5. Verify **routing** with Network Watcher → Next Hop
6. If using Azure Firewall/NVA, check firewall rules and UDRs
7. Test with `ping`, `telnet`, or `Test-NetConnection` from both sides

---

### Q5: Azure SQL Database performance is slow. How do you investigate?
**A:**
1. Check **DTU/vCore utilization** – are you hitting resource limits?
2. Review **Query Performance Insight** – find slow queries
3. Check for **missing indexes** (Automatic Tuning recommendations)
4. Look for **blocking queries** and **deadlocks**
5. Check **connection count** – connection pool exhaustion?
6. Review **database size** – is it near the limit?
7. Check **network latency** – is the app in the same region as the database?
8. Consider **scaling up** the tier or adding **read replicas**

---

### Q6: Terraform apply is failing with a "resource already exists" error. What do you do?
**A:**
1. The resource was created **outside Terraform** (manually or by another process)
2. **Option A:** Import the resource: `terraform import <resource> <azure-id>`
3. **Option B:** If you want Terraform to manage it, delete it in Azure first then apply
4. **Option C:** Use `data` source if you just need to reference it
5. **Prevention:** Enforce IaC-only changes via RBAC and Policy

---

### Q7: AKS pods are stuck in "Pending" state. What are the possible causes?
**A:**
1. **Insufficient resources** – nodes don't have enough CPU/memory. Enable Cluster Autoscaler
2. **No available nodes** – all nodes are at capacity
3. **Node selectors/taints** – pod can't find a matching node
4. **PVC binding failed** – persistent volume not available or wrong storage class
5. **Image pull errors** – wrong image name or ACR auth issue
6. **Resource quotas** – namespace quota exceeded
7. Check: `kubectl describe pod <pod-name>` for detailed events

---

### Q8: Azure Storage is returning 403 (Forbidden) errors. What do you check?
**A:**
1. **SAS token expired** or incorrect permissions
2. **Firewall rules** blocking your IP
3. **Private Endpoint** not configured (public access disabled)
4. **RBAC** role not assigned (if using Azure AD auth)
5. **Access keys** rotated (using old key)
6. **CORS** not configured (for browser-based access)
7. **IP restriction** – your IP not in the allowed list
8. Check **Storage Analytics logs** for detailed error info

---

### Q9: An Azure Pipeline is taking 30+ minutes to run. How do you optimize?
**A:**
1. **Cache dependencies** (npm, NuGet packages) using pipeline caching
2. **Parallelize** – run independent jobs simultaneously
3. **Use self-hosted agents** with pre-installed tools
4. **Reduce test scope** – run full tests only on main branch
5. **Docker layer caching** for container builds
6. **Incremental builds** – only build changed projects
7. **Use artifacts** instead of rebuilding in deploy stage
8. Review each step's duration in pipeline logs to find bottlenecks

---

### Q10: Your Azure Function is experiencing cold starts. How do you fix it?
**A:**
1. **Premium Plan:** Pre-warmed instances, no cold starts
2. **Minimize dependencies:** Fewer packages = faster startup
3. **Use lightweight runtime:** Choose smaller base images
4. **Keep functions warm:** Timer trigger every few minutes (hack, not recommended)
5. **Optimize code:** Lazy-load heavy dependencies
6. Consider **App Service Plan** for always-on workloads
7. Use **Dedicated Plan** with "Always On" enabled

---

### Q11: Users report intermittent timeouts accessing your web application. How do you troubleshoot?
**A:**
1. Check **Application Insights → Response Time** for spikes
2. Check **dependency performance** (database, API calls)
3. Review **server metrics** – CPU, memory, thread count
4. Check **auto-scale history** – did scaling lag behind demand?
5. Check **Application Gateway/Load Balancer health probes**
6. Review **connection limits** – too many concurrent connections?
7. Check **DNS resolution** – intermittent DNS failures?
8. Look at **network throttling** – bandwidth limits hit?

---

### Q12: How do you troubleshoot Azure ExpressRoute connectivity issues?
**A:**
1. Check **Circuit status** – is it provisioned and enabled?
2. Verify **BGP peering** state on both sides
3. Check **route tables** – are routes being advertised correctly?
4. Verify **ARP tables** – Layer 2 connectivity working?
5. Use **Network Watcher → Connection Troubleshoot**
6. Check with your **ExpressRoute provider** for circuit issues
7. Verify **firewall/UDR** rules aren't blocking traffic
8. Check **ExpressRoute Monitor** in Network Watcher
