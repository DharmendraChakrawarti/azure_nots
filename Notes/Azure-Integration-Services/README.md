# 🔗 Azure Integration Services

## What are Integration Services?

**In simple words:** Integration Services help **connect different applications, data, and systems** together – whether they're in Azure, on-premises, or in other clouds.

> 💡 **Integration = Making different apps talk to each other.**

---

## Azure Service Bus

### What is Service Bus?

A **fully managed enterprise message broker** for reliable message delivery between applications.

> 💡 **Service Bus = A reliable post office** for your applications. Messages are guaranteed to arrive, even if the receiver is temporarily offline.

### Queues vs Topics

| Feature | Queue | Topic |
|---------|-------|-------|
| Pattern | **Point-to-point** (1 sender → 1 receiver) | **Publish-subscribe** (1 sender → many receivers) |
| Receivers | One consumer processes each message | Multiple subscriptions, each gets a copy |
| Use case | Order processing, job queue | Notifications, fan-out |

```
Queue:
  Sender → [msg1, msg2, msg3] → Single Receiver

Topic:
  Sender → [msg1, msg2, msg3] → Subscription A → Receiver 1
                                → Subscription B → Receiver 2
                                → Subscription C → Receiver 3
```

### Key Features

| Feature | Description |
|---------|-------------|
| **Message sessions** | FIFO ordering guarantee |
| **Dead-letter queue** | Failed messages go here for investigation |
| **Duplicate detection** | Prevents processing the same message twice |
| **Scheduled delivery** | Send messages at a future time |
| **Auto-forwarding** | Chain queues/topics together |
| **Message TTL** | Messages expire after a set time |
| **Transactions** | Atomic operations across queues |

### Tiers

| Tier | Features |
|------|----------|
| **Basic** | Queues only, 256 KB messages |
| **Standard** | Queues + Topics, 256 KB messages |
| **Premium** | Dedicated resources, 100 MB messages, VNet, CMEK |

### Service Bus vs Storage Queue

| Feature | Service Bus | Storage Queue |
|---------|-------------|--------------|
| Max message size | 256 KB (Standard) / 100 MB (Premium) | 64 KB |
| Queue size | 1-80 GB | Unlimited |
| Delivery guarantee | At-least-once, at-most-once | At-least-once |
| Ordering | FIFO (sessions) | No guarantee |
| Pub/sub (topics) | ✅ | ❌ |
| Dead-letter queue | ✅ | ❌ |
| Cost | Higher | Lower |
| Use case | Enterprise messaging | Simple task queues |

---

## Azure Event Hub

### What is Event Hub?

A **big data streaming platform** that can ingest millions of events per second.

> 💡 **Event Hub = A giant funnel** that collects massive amounts of data (telemetry, logs, events) for processing.

### Key Concepts

| Concept | Meaning |
|---------|---------|
| **Producer** | App that sends events |
| **Consumer** | App that reads events |
| **Partition** | A shard of events (for parallelism) |
| **Consumer Group** | A view/cursor for a set of consumers |
| **Capture** | Auto-save events to Blob Storage / Data Lake |
| **Event Processor** | SDK that handles partition reading |

### How It Works

```
Producers                Event Hub              Consumers
─────────                ──────────             ──────────
IoT devices    ─┐    ┌─ Partition 0 ──→  Consumer Group 1 → Analytics
Web apps       ──┤───├─ Partition 1 ──→  Consumer Group 2 → Dashboard
Mobile apps    ──┤   ├─ Partition 2 ──→  (same events, different speed)
Log collectors ─┘    └─ Partition 3 ──→
```

### Tiers

| Tier | Throughput |
|------|-----------|
| **Basic** | 1 consumer group, 1 day retention |
| **Standard** | 20 consumer groups, 7 days retention |
| **Premium** | Dynamic partitions, 90 days retention |
| **Dedicated** | Reserved capacity, 90 days retention |

---

## Azure API Management (APIM)

### What is APIM?

A **gateway and management platform** for your APIs. It sits in front of your APIs and adds security, throttling, analytics, and documentation.

> 💡 **APIM = A bouncer + receptionist for your APIs.** It controls who gets in, how often, and keeps records.

### Key Components

| Component | Purpose |
|-----------|---------|
| **API Gateway** | Routes requests, enforces policies |
| **Developer Portal** | Documentation site for API consumers |
| **Management Plane** | Admin interface for API setup |

### APIM Policies

```xml
<!-- Rate limiting -->
<rate-limit calls="100" renewal-period="60" />

<!-- JWT validation -->
<validate-jwt header-name="Authorization">
    <issuer-signing-keys>
        <key>your-signing-key</key>
    </issuer-signing-keys>
</validate-jwt>

<!-- Transform response -->
<set-header name="X-Custom-Header" exists-action="override">
    <value>CustomValue</value>
</set-header>
```

### APIM Features

| Feature | Description |
|---------|-------------|
| **Rate limiting** | Limit calls per subscription/user |
| **Authentication** | JWT, OAuth 2.0, API keys, certificates |
| **Caching** | Cache responses for better performance |
| **Transformation** | Modify request/response payloads |
| **Monitoring** | Analytics, logging, Application Insights |
| **Versioning** | Manage multiple API versions |
| **Mocking** | Return mock responses during development |
| **IP filtering** | Allow/block specific IPs |

### APIM Tiers

| Tier | Use Case |
|------|----------|
| **Consumption** | Serverless, pay-per-call |
| **Developer** | Dev/test (no SLA) |
| **Basic** | Small production |
| **Standard** | Medium production |
| **Premium** | Enterprise, multi-region, VNet |

---

## Azure Event Grid

(Covered in Azure-Serverless notes – quick recap here)

- **Event routing** service
- Reactive, event-driven architecture
- Sources: Blob Storage, Resource Groups, IoT Hub, custom
- Handlers: Functions, Logic Apps, Webhooks, Event Hub

---

## Azure Relay

### What is Azure Relay?

Enables **hybrid connections** between on-premises services and the cloud **without opening firewall ports**.

> 💡 **Relay = A middleman** that connects your on-prem app to the cloud without opening ports.

### Types

| Type | Protocol | Use Case |
|------|----------|----------|
| **Hybrid Connections** | WebSockets / HTTP | Modern hybrid scenarios |
| **WCF Relay** | WCF protocols | Legacy .NET apps |

---

## Integration Comparison

| Service | Pattern | Use Case |
|---------|---------|----------|
| **Service Bus** | Message queue/topic | Reliable enterprise messaging |
| **Event Hub** | Event streaming | Big data ingestion (millions/sec) |
| **Event Grid** | Event routing | React to state changes |
| **Logic Apps** | Workflow | Business process automation |
| **APIM** | API gateway | API management and security |
| **Azure Relay** | Hybrid connection | On-prem to cloud without VPN |

### When to Use What?

```
Need reliable messaging?           → Service Bus
Need to ingest millions of events? → Event Hub
Need to react to Azure events?     → Event Grid
Need to connect APIs?              → API Management
Need to connect on-prem?           → Azure Relay (or VPN/ExpressRoute)
Need to orchestrate workflow?      → Logic Apps
```

---

## Best Practices

1. ✅ Use **Service Bus** for critical business transactions (guaranteed delivery)
2. ✅ Use **Event Hub** for telemetry/logging at scale
3. ✅ Use **Event Grid** for reacting to Azure resource events
4. ✅ Use **APIM** in front of all public APIs (security + throttling)
5. ✅ Enable **dead-letter queues** on Service Bus for failed message handling
6. ✅ Use **Event Hub Capture** to save events to storage for compliance
7. ✅ Use **managed identities** for authentication between services

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Service Bus | Enterprise message broker (queues + topics) |
| Event Hub | Big data event streaming platform |
| Event Grid | Lightweight event routing (pub/sub) |
| APIM | API gateway with security, throttling, analytics |
| Azure Relay | Connect on-prem to cloud without VPN |
