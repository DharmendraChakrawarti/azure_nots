# ⚡ Azure Serverless

## What is Serverless?

**In simple words:** Serverless means you **write code and Azure runs it** – no servers to manage, no infrastructure to worry about. You pay only when your code runs.

> 💡 **Serverless ≠ "no servers."** Servers exist, but **you don't see or manage them.** Azure handles everything.

### Benefits of Serverless

| Benefit | Meaning |
|---------|---------|
| **No infrastructure** | No VMs, no patching, no OS management |
| **Auto-scale** | Scales automatically with demand (0 to millions) |
| **Pay-per-execution** | Pay only when code runs (no idle costs) |
| **Fast deployment** | Deploy code in seconds |
| **Event-driven** | Triggered by events (HTTP, queue, timer, etc.) |

---

## Azure Functions

### What is Azure Functions?

A **serverless compute service** that lets you run small pieces of code (functions) in response to events.

> 💡 **Azure Functions = Run a piece of code when something happens.**  
> Example: "When a file is uploaded to Blob Storage → resize the image."

### Triggers and Bindings

**Trigger** = What starts the function (one per function)  
**Binding** = Input/output data connection (zero or many)

| Trigger Type | Event |
|-------------|-------|
| **HTTP** | API call / webhook |
| **Timer** | Schedule (cron) |
| **Blob Storage** | File uploaded/changed |
| **Queue Storage** | Message arrives in queue |
| **Service Bus** | Message arrives in Service Bus |
| **Event Hub** | Event arrives in Event Hub |
| **Event Grid** | Event Grid event |
| **Cosmos DB** | Document created/updated |

### Function Example (Python)

```python
import azure.functions as func

app = func.FunctionApp()

@app.route(route="hello")     # HTTP trigger
def hello(req: func.HttpRequest) -> func.HttpResponse:
    name = req.params.get('name', 'World')
    return func.HttpResponse(f"Hello, {name}!")

@app.timer_trigger(schedule="0 */5 * * * *")   # Every 5 minutes
def cleanup(timer: func.TimerRequest):
    # Clean up old records
    pass

@app.blob_trigger(arg_name="blob", path="uploads/{name}")
def process_image(blob: func.InputStream):
    # Resize uploaded image
    pass
```

### Function Example (JavaScript)

```javascript
const { app } = require('@azure/functions');

app.http('hello', {
    methods: ['GET'],
    handler: async (request, context) => {
        const name = request.query.get('name') || 'World';
        return { body: `Hello, ${name}!` };
    }
});
```

### Hosting Plans

| Plan | Scaling | Timeout | Use Case |
|------|---------|---------|----------|
| **Consumption** | Auto (0 to ∞) | 5 min (max 10) | Event-driven, variable load |
| **Premium** | Pre-warmed instances | 30 min (unlimited) | No cold start, VNet |
| **Dedicated (App Service)** | Manual/auto | Unlimited | Existing App Service plan |

### Cold Start

- **Cold start** = Delay when a function runs for the first time (or after being idle)
- Consumption plan has cold starts
- **Premium plan** keeps instances warm (no cold start)

---

## Azure Logic Apps

### What is Logic Apps?

A **visual workflow tool** to automate business processes by connecting services and apps – **no code needed**.

> 💡 **Logic Apps = IFTTT or Zapier for enterprise.** Connect apps and services with a visual designer.

### How Logic Apps Work

```
Trigger → Action → Action → Action
```

### Example Workflows

```
1. When email arrives with attachment → Save to OneDrive → Send Teams notification

2. When new order in Salesforce → Create record in SQL → Send confirmation email

3. When file uploaded to Blob → Call Azure Function to process → Store results in Cosmos DB

4. On schedule (daily) → Query database → Generate report → Email to manager
```

### Key Features

| Feature | Description |
|---------|-------------|
| **400+ connectors** | Connect to Microsoft 365, Salesforce, SAP, Slack, etc. |
| **Visual designer** | Drag-and-drop workflow builder |
| **Conditions/Loops** | If-then-else logic, for-each loops |
| **Error handling** | Retry policies, try-catch blocks |
| **B2B integration** | EDI, AS2, X12 for enterprise integration |

### Logic Apps Pricing

| Type | Pricing | Use Case |
|------|---------|----------|
| **Consumption** | Pay per action/trigger | Low-volume, simple workflows |
| **Standard** | Fixed price (like App Service) | High-volume, enterprise |

### Azure Functions vs Logic Apps

| Feature | Azure Functions | Logic Apps |
|---------|----------------|-----------|
| Development | Code (C#, Python, JS) | Visual designer (low-code) |
| Execution | Event-driven code | Workflow automation |
| Connectors | You build connections | 400+ built-in connectors |
| Monitoring | Application Insights | Built-in run history |
| Use case | Custom logic, APIs | Business process automation |
| Best for | Developers | Business analysts + developers |

---

## Azure Event Grid

### What is Event Grid?

A **fully managed event routing service**. It delivers events from sources to handlers.

> 💡 **Event Grid = A post office for events.** When something happens, Event Grid delivers the news to whoever needs it.

### How It Works

```
Event Source → Event Grid → Event Handler(s)
```

### Event Sources and Handlers

| Sources (publishers) | Handlers (subscribers) |
|---------------------|----------------------|
| Azure Blob Storage | Azure Functions |
| Azure Resource Groups | Logic Apps |
| Azure Service Bus | Event Hubs |
| Azure IoT Hub | Webhooks |
| Custom apps | Storage Queue |

### Example

```
When a blob is uploaded to Storage (Event Source)
  → Event Grid sends event
    → Azure Function processes the image (Event Handler)
    → Logic App sends notification (Event Handler)
```

### Event Grid vs Event Hub vs Service Bus

| Feature | Event Grid | Event Hub | Service Bus |
|---------|-----------|-----------|-------------|
| Purpose | Event routing | Event streaming | Message queue |
| Pattern | Pub/sub (reactive) | Stream processing | Queue/topic |
| Throughput | Millions of events/sec | Millions of events/sec | Thousands of messages/sec |
| Ordering | No guarantee | Per partition | FIFO (sessions) |
| Use case | React to state changes | Telemetry, logs | Business transactions |

---

## Durable Functions

### What are Durable Functions?

An extension of Azure Functions that lets you write **stateful, long-running workflows** in code.

> 💡 **Durable Functions = Azure Functions that remember what they did.** They can wait, retry, and orchestrate other functions.

### Patterns

| Pattern | Use Case |
|---------|----------|
| **Function Chaining** | Run functions in sequence: A → B → C |
| **Fan-out/Fan-in** | Run multiple functions in parallel, then aggregate |
| **Async HTTP API** | Start long process, poll for result |
| **Monitor** | Periodic checks until condition is met |
| **Human Interaction** | Wait for approval before continuing |

### Example: Function Chaining

```python
# Orchestrator function
@app.orchestration_trigger(context_name="context")
def orchestrator(context):
    result1 = yield context.call_activity("step1", "input")
    result2 = yield context.call_activity("step2", result1)
    result3 = yield context.call_activity("step3", result2)
    return result3
```

---

## Azure API Management (APIM)

Quick overview (detailed in Integration Services):

- **Gateway** for your APIs
- Rate limiting, authentication, caching, analytics
- Developer portal for API consumers

---

## Best Practices

1. ✅ Use **Azure Functions** for event-driven, stateless operations
2. ✅ Use **Logic Apps** for integrating services without writing code
3. ✅ Use **Durable Functions** for stateful, long-running workflows
4. ✅ Use **Event Grid** for reactive event-driven architectures
5. ✅ Choose **Consumption plan** for variable workloads (cost savings)
6. ✅ Choose **Premium plan** if you need VNet integration or no cold starts
7. ✅ Use **Application Insights** to monitor function performance
8. ✅ Keep functions **small and focused** (single responsibility)
9. ✅ Use **managed identities** for authentication (no keys in code)

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Azure Functions | Run code on events (serverless compute) |
| Logic Apps | Visual workflow automation (low-code) |
| Event Grid | Event routing service (pub/sub) |
| Durable Functions | Stateful, long-running function workflows |
| Cold Start | Delay when function runs for the first time |
| Triggers | What starts a function (HTTP, timer, blob, queue) |
| Bindings | Auto-connected input/output data for functions |
