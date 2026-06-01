# 📊 Azure Monitoring

## What is Azure Monitoring?

**In simple words:** Monitoring = **watching your resources** to make sure everything is running smoothly. If something goes wrong, you get alerted before your users notice.

> 💡 **Monitoring is like a health checkup for your cloud.** It tells you what's healthy, what's sick, and what needs attention.

---

## Azure Monitor

### What is Azure Monitor?

Azure Monitor is the **central monitoring platform** in Azure. It collects data from all Azure resources and gives you insights, alerts, and visualizations.

### What Does Azure Monitor Collect?

| Data Type | What It Is | Example |
|-----------|-----------|---------|
| **Metrics** | Numerical values at regular intervals | CPU %, memory usage, request count |
| **Logs** | Detailed records of events | Error logs, audit logs, activity logs |
| **Traces** | Application execution paths | Request flow through microservices |

### Azure Monitor Architecture

```
Data Sources                    Azure Monitor                    Actions
─────────────                   ─────────────                    ───────
Applications     ──┐                                    ┌──  Alerts
VMs               ──┤        ┌─────────────────┐       ├──  Dashboards
Containers        ──┤───────→│  Azure Monitor   │──────├──  Workbooks
Network           ──┤        │ (Metrics + Logs) │       ├──  Power BI
Custom sources    ──┘        └─────────────────┘       └──  Autoscale
```

---

## Azure Monitor Metrics

- **Real-time** numerical data
- Stored for **93 days** by default
- Visualized in **Metrics Explorer** (charts and graphs)
- Examples: CPU utilization, disk IOPS, network bandwidth

```
Common Metrics:
├── VM: CPU %, Memory %, Disk reads/writes
├── App Service: Response time, Request count, HTTP errors
├── Storage: Transactions, Latency, Capacity
└── SQL: DTU consumption, Connection count, Deadlocks
```

---

## Azure Monitor Logs (Log Analytics)

### What is Log Analytics?

A **powerful query engine** that lets you search and analyze log data using **KQL (Kusto Query Language)**.

> 💡 **Log Analytics = A search engine for your cloud logs.** Ask it anything about your resources.

### Log Analytics Workspace

- **Central repository** for all log data
- Resources send logs to this workspace
- You can have multiple workspaces (but one is usually enough)

### KQL Examples

```kusto
// Find all errors in the last 24 hours
AzureDiagnostics
| where TimeGenerated > ago(24h)
| where Level == "Error"
| summarize count() by ResourceType
| order by count_ desc

// Top 10 slowest requests
requests
| where timestamp > ago(1h)
| top 10 by duration desc
| project name, duration, resultCode

// VM CPU usage over 90%
Perf
| where CounterName == "% Processor Time"
| where CounterValue > 90
| summarize avg(CounterValue) by Computer, bin(TimeGenerated, 5m)
```

---

## Application Insights

### What is Application Insights?

An **Application Performance Monitoring (APM)** tool for your web applications.

> 💡 **Application Insights = A doctor for your app.** It tells you how fast your app responds, where errors happen, and how users interact with it.

### What It Monitors

| Feature | What It Does |
|---------|-------------|
| **Request rates** | How many requests your app gets |
| **Response times** | How fast your app responds |
| **Failure rates** | How often requests fail |
| **Dependencies** | Performance of databases, APIs, external services |
| **Exceptions** | Detailed error information with stack traces |
| **Page views** | User behavior in the browser |
| **Custom events** | Your own custom telemetry |

### Key Features

- **Live Metrics Stream** – real-time view of your app
- **Application Map** – visual dependency map
- **Smart Detection** – AI-based anomaly detection
- **Availability Tests** – ping your app from multiple locations
- **User Flows** – see how users navigate your app
- **Distributed Tracing** – trace requests across microservices

### Setup

```csharp
// .NET – Add to your app
builder.Services.AddApplicationInsightsTelemetry();
```

```python
# Python – Add to your app
from applicationinsights import TelemetryClient
tc = TelemetryClient('<your-instrumentation-key>')
tc.track_event('UserLoggedIn')
```

---

## Alerts

### What are Alerts?

**Notifications** that fire when something goes wrong (or right) based on conditions you define.

### Alert Components

```
Alert Rule
├── Target Resource (which resource to watch)
├── Condition (what triggers the alert)
│   ├── Metric Alert: CPU > 90% for 5 minutes
│   ├── Log Alert: Error count > 10 in last hour
│   └── Activity Log Alert: VM deleted, role assigned
├── Action Group (what happens when alert fires)
│   ├── Email
│   ├── SMS
│   ├── Webhook
│   ├── Azure Function
│   ├── Logic App
│   └── ITSM connector
└── Severity (0=Critical to 4=Verbose)
```

### Alert Types

| Type | Based On | Example |
|------|----------|---------|
| **Metric Alert** | Metric values | CPU > 80% for 10 min |
| **Log Search Alert** | Log query results | Error count > 50 in 1 hr |
| **Activity Log Alert** | Azure operations | VM deleted, NSG changed |
| **Smart Detection** | AI anomaly detection | Sudden spike in failures |

---

## Azure Activity Log

### What is Activity Log?

Records **all management operations** on your Azure resources.

> 💡 **Activity Log = A security camera for Azure.** It records who did what, when, and from where.

### What It Captures

- Who created/deleted/modified a resource
- RBAC role assignments
- Service health events
- Resource provider operations

```
Example:
"User john@company.com deleted VM 'prod-web-01' at 2024-03-15 10:30 UTC from IP 203.0.113.50"
```

- Retained for **90 days** (send to Log Analytics for longer retention)

---

## Azure Diagnostics Settings

### What are Diagnostic Settings?

Configuration to **route logs and metrics** from Azure resources to a destination.

### Destinations

| Destination | Use Case |
|-------------|----------|
| **Log Analytics Workspace** | Querying and analysis |
| **Storage Account** | Long-term archival |
| **Event Hub** | Stream to external tools (Splunk, Datadog) |
| **Partner Solutions** | Third-party monitoring tools |

```
Azure Resource → Diagnostic Settings → Log Analytics / Storage / Event Hub
```

---

## Azure Dashboards

- **Custom dashboards** in the Azure Portal
- Pin charts, metrics, queries, and resource views
- Share with team members
- Supports **Markdown** tiles for documentation

---

## Azure Workbooks

- **Interactive reports** combining metrics, logs, and text
- More powerful than dashboards
- Supports parameters, dropdowns, and dynamic queries
- Templates available for common scenarios

---

## Azure Service Health

### What is Service Health?

Shows you the **health of Azure services** in the regions you use.

### Three Components

| Component | What It Shows |
|-----------|-------------|
| **Azure Status** | Global Azure health (status.azure.com) |
| **Service Health** | Issues affecting YOUR subscriptions/regions |
| **Resource Health** | Health of YOUR specific resources |

---

## Network Watcher Monitoring Tools

| Tool | Purpose |
|------|---------|
| **Connection Monitor** | Continuous connectivity checking |
| **NSG Flow Logs** | Track traffic through NSGs |
| **Traffic Analytics** | Visualize network traffic patterns |

---

## Azure Advisor

- **Free recommendations** to improve your Azure setup
- Categories: Cost, Security, Reliability, Performance, Operational Excellence
- Example: "VM myVM has been running at 5% CPU – consider downsizing"

---

## Best Practices

1. ✅ Create a **single Log Analytics Workspace** for centralized monitoring
2. ✅ Enable **diagnostic settings** on all production resources
3. ✅ Use **Application Insights** for all web applications
4. ✅ Set up **alerts** for critical metrics (CPU, memory, errors, response time)
5. ✅ Use **Action Groups** to notify the right team (email, SMS, webhook)
6. ✅ Send **Activity Logs** to Log Analytics for long-term retention
7. ✅ Create **dashboards** for team visibility
8. ✅ Review **Azure Advisor** recommendations regularly
9. ✅ Use **availability tests** to monitor app uptime from outside

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Azure Monitor | Central platform for metrics, logs, and alerts |
| Log Analytics | Query engine for logs using KQL |
| Application Insights | APM for web applications |
| Alerts | Notifications when conditions are met |
| Activity Log | Records all Azure management operations |
| Diagnostic Settings | Route logs/metrics to destinations |
| Service Health | Azure service status for your resources |
| Advisor | Free optimization recommendations |
