# 🐳 Azure Containers and AKS

## What are Containers?

**In simple words:** A container is a **lightweight package** that bundles your app + all its dependencies together so it runs the same everywhere.

> 💡 **Container = A shipping container.** Just like a shipping container can be moved anywhere by truck, ship, or train – your app container can run on any machine.

### Containers vs VMs

| Feature | VM | Container |
|---------|-----|-----------|
| OS | Full OS per VM | Shares host OS kernel |
| Size | GBs | MBs |
| Startup | Minutes | Seconds |
| Isolation | Strong (hardware-level) | Process-level |
| Density | 10-20 per host | 100s per host |
| Use case | Legacy apps, full OS needs | Microservices, modern apps |

```
VM approach:                    Container approach:
┌─────────────────┐            ┌──────┬──────┬──────┐
│  App  │  App    │            │App1  │App2  │App3  │
├───────┼─────────┤            ├──────┴──────┴──────┤
│ OS    │  OS     │            │    Container Runtime│
├───────┴─────────┤            ├────────────────────┤
│   Hypervisor    │            │     Host OS        │
├─────────────────┤            ├────────────────────┤
│   Hardware      │            │   Hardware         │
└─────────────────┘            └────────────────────┘
```

---

## Docker Basics

### What is Docker?

The **most popular tool** for creating and running containers.

### Key Docker Concepts

| Concept | Meaning |
|---------|---------|
| **Image** | A template/blueprint for a container (read-only) |
| **Container** | A running instance of an image |
| **Dockerfile** | Instructions to build an image |
| **Registry** | A store for container images (like Docker Hub, ACR) |
| **Volume** | Persistent storage for containers |

### Dockerfile Example

```dockerfile
# Start from a base image
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Start the app
CMD ["node", "server.js"]
```

```bash
# Build the image
docker build -t myapp:v1 .

# Run the container
docker run -d -p 3000:3000 myapp:v1
```

---

## Azure Container Registry (ACR)

### What is ACR?

A **private Docker registry** in Azure to store your container images.

> 💡 **ACR = Your private image warehouse.** Like Docker Hub, but private and in Azure.

### ACR Tiers

| Tier | Storage | Use Case |
|------|---------|----------|
| **Basic** | 10 GB | Dev/test, personal |
| **Standard** | 100 GB | Production, small teams |
| **Premium** | 500 GB | Enterprise, geo-replication, private endpoint |

### ACR Features

| Feature | Description |
|---------|-------------|
| **Geo-replication** | Replicate images across regions (Premium) |
| **Image scanning** | Scan for vulnerabilities (with Defender) |
| **Tasks** | Build images in the cloud (no local Docker needed) |
| **Webhooks** | Trigger actions when image is pushed |
| **Content trust** | Sign and verify images |

```bash
# Create ACR
az acr create --name myacr --resource-group myRG --sku Standard

# Build image in ACR (no local Docker needed!)
az acr build --registry myacr --image myapp:v1 .

# Login to ACR
az acr login --name myacr

# Push image
docker tag myapp:v1 myacr.azurecr.io/myapp:v1
docker push myacr.azurecr.io/myapp:v1
```

---

## Azure Container Instances (ACI)

### What is ACI?

The **quickest way to run a container** in Azure. No cluster to manage, no orchestration.

> 💡 **ACI = Instant container.** Give it an image, it runs. Pay by the second.

### Key Features

- **Serverless** – no VMs to manage
- **Fast startup** – seconds to launch
- **Per-second billing**
- Supports **Linux and Windows** containers
- Supports **container groups** (multiple containers sharing resources)

### Container Groups

Multiple containers sharing the same host (like Docker Compose):

```
Container Group (shared network + storage)
├── Container 1: Web app (port 80)
├── Container 2: Logging sidecar
└── Shared Volume: /data
```

### When to Use ACI

| Use Case | Why ACI |
|----------|---------|
| Quick testing | Fast, no setup |
| Batch jobs | Run and stop |
| CI/CD build agents | Temporary workers |
| Simple microservices | No orchestration needed |
| Event-driven tasks | Triggered by Logic Apps, Functions |

---

## Azure Kubernetes Service (AKS)

### What is Kubernetes (K8s)?

An **open-source container orchestration platform** that automates deploying, scaling, and managing containerized applications.

> 💡 **Kubernetes = A conductor for your containers.** It decides which containers run where, scales them up/down, and restarts failed ones.

### What is AKS?

AKS is the **managed Kubernetes service** on Azure. Azure manages the control plane, you manage the worker nodes.

```
AKS Cluster
├── Control Plane (Managed by Azure – FREE)
│   ├── API Server
│   ├── Scheduler
│   ├── Controller Manager
│   └── etcd (state store)
│
└── Worker Nodes (Managed by YOU – you pay for VMs)
    ├── Node Pool 1 (System)
    │   ├── Node 1 → [Pod1, Pod2]
    │   └── Node 2 → [Pod3, Pod4]
    └── Node Pool 2 (User)
        ├── Node 3 → [Pod5, Pod6]
        └── Node 4 → [Pod7, Pod8]
```

### Key Kubernetes Concepts

| Concept | Meaning |
|---------|---------|
| **Pod** | Smallest unit – one or more containers |
| **Node** | A VM that runs pods |
| **Node Pool** | Group of nodes with same configuration |
| **Deployment** | Manages replica sets and rolling updates |
| **Service** | Exposes pods to network traffic |
| **Namespace** | Logical grouping of resources |
| **Ingress** | Routes external HTTP traffic to services |
| **ConfigMap** | Store configuration data |
| **Secret** | Store sensitive data (passwords, tokens) |
| **PersistentVolume** | Storage that survives pod restarts |

### Creating an AKS Cluster

```bash
# Create AKS cluster
az aks create \
  --resource-group myRG \
  --name myAKS \
  --node-count 3 \
  --node-vm-size Standard_B2s \
  --enable-managed-identity \
  --generate-ssh-keys

# Get credentials (configure kubectl)
az aks get-credentials --resource-group myRG --name myAKS

# Verify
kubectl get nodes
```

### Kubernetes YAML Examples

```yaml
# Deployment – runs 3 replicas of your app
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: myacr.azurecr.io/myapp:v1
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "250m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
---
# Service – exposes the deployment
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 80
  selector:
    app: myapp
```

### AKS Networking

| Network Model | How It Works |
|--------------|-------------|
| **kubenet** | Pods get IPs from a separate network (NAT) – simpler |
| **Azure CNI** | Pods get IPs from VNet subnet – better integration |
| **Azure CNI Overlay** | Pods get IPs from overlay network – saves IP addresses |

### AKS Scaling

| Type | What It Does |
|------|-------------|
| **HPA (Horizontal Pod Autoscaler)** | Scale pods based on CPU/memory |
| **Cluster Autoscaler** | Add/remove nodes based on pending pods |
| **KEDA** | Event-driven autoscaling (queue length, etc.) |

### AKS Storage

| Storage Type | Persistence | Use Case |
|-------------|-------------|----------|
| **emptyDir** | Deleted with pod | Temp files, cache |
| **Azure Disk** | Persistent, single node | Databases |
| **Azure Files** | Persistent, multi-node | Shared config, uploads |

---

## Helm

### What is Helm?

A **package manager for Kubernetes** (like apt/yum for Linux or npm for Node.js).

> 💡 **Helm = npm for Kubernetes.** Install complex apps with one command.

```bash
# Add a chart repository
helm repo add bitnami https://charts.bitnami.com/bitnami

# Install WordPress with one command!
helm install my-wordpress bitnami/wordpress

# List installed releases
helm list

# Upgrade a release
helm upgrade my-wordpress bitnami/wordpress --set service.type=ClusterIP
```

---

## ACI vs AKS Comparison

| Feature | ACI | AKS |
|---------|-----|-----|
| Complexity | Very simple | Complex |
| Orchestration | None | Full Kubernetes |
| Scaling | Manual | Auto (HPA, Cluster Autoscaler) |
| Networking | Basic | Full Kubernetes networking |
| Storage | Azure Files volumes | Persistent volumes |
| Cost | Pay per container per second | Pay for VM nodes |
| Use case | Quick jobs, simple apps | Production microservices |

---

## Best Practices

1. ✅ Use **ACR** (private registry) instead of Docker Hub for production
2. ✅ Use **Managed Identity** for AKS to access ACR and other Azure services
3. ✅ Enable **Cluster Autoscaler** for dynamic workloads
4. ✅ Use **namespaces** to organize workloads (dev, staging, prod)
5. ✅ Set **resource requests and limits** on all pods
6. ✅ Use **Helm** for deploying complex applications
7. ✅ Enable **Container Insights** for monitoring
8. ✅ Use **Network Policies** to control pod-to-pod traffic
9. ✅ Scan container images for **vulnerabilities** (Defender for Containers)
10. ✅ Use **multiple node pools** (system + user workloads)

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Container | Lightweight package with app + dependencies |
| Docker | Tool to build and run containers |
| ACR | Private container image registry |
| ACI | Run single containers quickly (serverless) |
| AKS | Managed Kubernetes for container orchestration |
| Pod | Smallest Kubernetes unit (one or more containers) |
| Helm | Package manager for Kubernetes |
| KEDA | Event-driven autoscaling for Kubernetes |
