# 🐳 Azure AKS Interview Q&A

### Q1: What is the difference between Docker and Kubernetes?
**A:**
- **Docker:** Builds and runs **individual containers** (packaging technology)
- **Kubernetes:** **Orchestrates** multiple containers (manages deployments, scaling, networking, health)
- Docker = single musician. Kubernetes = the orchestra conductor

---

### Q2: What is AKS and what does Azure manage?
**A:** Azure Kubernetes Service is a **managed Kubernetes** service:
- **Azure manages:** Control plane (API server, scheduler, etcd, controller manager) – FREE
- **You manage:** Worker nodes (VMs), your applications, networking config
- You pay only for the **worker node VMs**

---

### Q3: What is a Pod, and how does it differ from a Container?
**A:**
- A **Pod** is the smallest deployable unit in Kubernetes
- A Pod can contain **one or more containers** that share network and storage
- Containers in the same Pod share the same IP address and can communicate via localhost
- Usually: 1 Pod = 1 main container (+ optional sidecar containers)

---

### Q4: What are Node Pools in AKS?
**A:** Groups of nodes with the **same VM size and configuration**:
- **System node pool:** Runs Kubernetes system pods (mandatory)
- **User node pool:** Runs your application workloads
- You can have multiple user pools with different VM sizes (e.g., GPU pool for ML)

---

### Q5: How does AKS scaling work?
**A:**
| Type | What It Scales |
|------|---------------|
| **HPA (Horizontal Pod Autoscaler)** | Adds/removes pods based on CPU/memory |
| **Cluster Autoscaler** | Adds/removes nodes when pods can't be scheduled |
| **KEDA** | Event-driven scaling (queue length, custom metrics) |
| **Manual** | kubectl scale deployment --replicas=5 |

---

### Q6: What is the difference between a Deployment and a StatefulSet?
**A:**
| Feature | Deployment | StatefulSet |
|---------|-----------|-------------|
| Identity | Pods are interchangeable | Each pod has stable identity |
| Storage | Shared/no persistence | Individual persistent volumes |
| Naming | Random names (app-abc123) | Ordered names (app-0, app-1, app-2) |
| Use case | Stateless apps (web servers, APIs) | Stateful apps (databases, Kafka) |

---

### Q7: How do you expose an application in AKS?
**A:**
| Method | Access |
|--------|--------|
| **ClusterIP** (default) | Internal only (within cluster) |
| **NodePort** | External via node IP + port |
| **LoadBalancer** | External via Azure Load Balancer (public IP) |
| **Ingress** | HTTP/HTTPS routing via Ingress Controller (NGINX, AGIC) |

For production: Use **Ingress** with TLS termination.

---

### Q8: What is an Ingress Controller?
**A:** A Kubernetes component that manages **external HTTP/HTTPS access** to services:
- Routes traffic based on URL path or hostname
- Handles **TLS/SSL termination**
- Popular options: **NGINX Ingress Controller**, **Azure Application Gateway Ingress Controller (AGIC)**

---

### Q9: How do you store secrets in AKS?
**A:**
1. **Kubernetes Secrets:** Base64-encoded (not encrypted by default!)
2. **Better:** Use **Azure Key Vault** with **CSI Secrets Store Driver**
3. The CSI driver syncs secrets from Key Vault into pods
4. Use **Managed Identity** for AKS to access Key Vault
5. Never put secrets in YAML files committed to Git

---

### Q10: What is ACR and how does it integrate with AKS?
**A:** Azure Container Registry is a **private Docker registry**. Integration with AKS:
- Attach ACR to AKS: `az aks update --attach-acr myACR`
- AKS uses **Managed Identity** to pull images from ACR
- No need for Docker Hub or image pull secrets
- Use ACR Tasks to build images without local Docker

---

### Q11: How do you monitor AKS?
**A:**
1. **Container Insights:** Built-in monitoring for AKS (metrics, logs, topology)
2. **Prometheus + Grafana:** Open-source monitoring stack
3. **Azure Monitor:** Metrics and alerts for AKS cluster
4. **Log Analytics:** KQL queries on container logs
5. **kubectl top:** Quick resource usage check

---

### Q12: What are Network Policies in Kubernetes?
**A:** Firewall rules for **pod-to-pod traffic**. By default, all pods can communicate. Network Policies let you:
- Allow traffic only from specific pods/namespaces
- Block all traffic except explicitly allowed
- Requires a network policy plugin (Azure Network Policies or Calico)

---

### Q13: How do you perform a zero-downtime deployment in AKS?
**A:**
1. Use **Rolling Update** strategy (default in Deployments)
2. Set `maxUnavailable` and `maxSurge` appropriately
3. Define **readiness probes** (don't send traffic until pod is ready)
4. Define **liveness probes** (restart unhealthy pods)
5. Use **PodDisruptionBudget** to ensure minimum pods during updates

---

### Q14: What is Helm and why use it?
**A:** Helm is a **package manager for Kubernetes**:
- Install complex apps with one command (e.g., `helm install redis bitnami/redis`)
- **Charts** are packages with templates and default values
- **Values files** for environment-specific configuration
- Easy upgrades and rollbacks

---

### Q15: How do you handle persistent storage in AKS?
**A:**
| Storage Class | Backend | Access Mode | Use Case |
|--------------|---------|-------------|----------|
| **Azure Disk** | Managed Disk | ReadWriteOnce | Databases (single pod) |
| **Azure Files** | Azure Files | ReadWriteMany | Shared storage (multi-pod) |
| **Azure Blob** | Blob Storage | ReadWriteMany (via CSI) | Large file storage |

Use **PersistentVolumeClaim (PVC)** to request storage dynamically.
