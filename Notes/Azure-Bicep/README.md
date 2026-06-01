# 📐 Azure Bicep

## What is Bicep?

**In simple words:** Bicep is a **simpler way to write ARM templates** for Azure. Instead of complex JSON, you write clean, readable code to deploy Azure resources.

> 💡 **Bicep = ARM Templates made easy.** Same power, much simpler syntax.

---

## Why Bicep?

| Feature | ARM Templates (JSON) | Bicep |
|---------|---------------------|-------|
| Syntax | Verbose JSON | Clean, concise |
| Readability | Hard to read | Easy to read |
| Modules | Linked templates (complex) | Simple module system |
| Intellisense | Limited | Full VS Code support |
| Compilation | Direct JSON | Compiles to ARM JSON |
| Learning curve | Steep | Gentle |

### ARM Template vs Bicep (Same resource)

**ARM Template (JSON):**
```json
{
  "type": "Microsoft.Storage/storageAccounts",
  "apiVersion": "2021-02-01",
  "name": "mystorageaccount",
  "location": "[resourceGroup().location]",
  "sku": {
    "name": "Standard_LRS"
  },
  "kind": "StorageV2"
}
```

**Bicep:**
```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2021-02-01' = {
  name: 'mystorageaccount'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

> 💡 **Bicep is ~60% less code** than ARM JSON for the same resources!

---

## Getting Started

### Install Bicep

```bash
# Install with Azure CLI (recommended)
az bicep install

# Verify installation
az bicep version

# Or install VS Code extension: "Bicep" by Microsoft
```

### Core Commands

| Command | What It Does |
|---------|-------------|
| `az bicep build` | Compile Bicep → ARM JSON |
| `az bicep decompile` | Convert ARM JSON → Bicep |
| `az deployment group create` | Deploy Bicep to resource group |
| `az deployment sub create` | Deploy Bicep to subscription |

---

## Bicep Basics

### File Structure

```
project/
├── main.bicep         # Main deployment file
├── modules/           # Reusable modules
│   ├── vnet.bicep
│   ├── vm.bicep
│   └── storage.bicep
└── parameters/        # Environment-specific values
    ├── dev.bicepparam
    ├── staging.bicepparam
    └── prod.bicepparam
```

---

## Resource Examples

### Resource Group (Subscription-level deployment)

```bicep
// main.bicep (targetScope = 'subscription')
targetScope = 'subscription'

resource rg 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: 'my-resource-group'
  location: 'eastus'
  tags: {
    Environment: 'Production'
    Department: 'Engineering'
  }
}
```

### Storage Account

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: 'mystorageacct${uniqueString(resourceGroup().id)}'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    accessTier: 'Hot'
  }
}
```

### Virtual Network + Subnet

```bicep
resource vnet 'Microsoft.Network/virtualNetworks@2023-05-01' = {
  name: 'my-vnet'
  location: resourceGroup().location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.0.0.0/16'
      ]
    }
    subnets: [
      {
        name: 'web-subnet'
        properties: {
          addressPrefix: '10.0.1.0/24'
        }
      }
      {
        name: 'app-subnet'
        properties: {
          addressPrefix: '10.0.2.0/24'
        }
      }
    ]
  }
}
```

### App Service

```bicep
resource appServicePlan 'Microsoft.Web/serverfarms@2023-01-01' = {
  name: 'my-plan'
  location: resourceGroup().location
  sku: {
    name: 'S1'
    tier: 'Standard'
  }
}

resource webApp 'Microsoft.Web/sites@2023-01-01' = {
  name: 'my-web-app-${uniqueString(resourceGroup().id)}'
  location: resourceGroup().location
  properties: {
    serverFarmId: appServicePlan.id
    httpsOnly: true
    siteConfig: {
      minTlsVersion: '1.2'
      ftpsState: 'Disabled'
    }
  }
}
```

---

## Parameters

```bicep
// Parameters with types, defaults, and validation
@description('Name of the environment')
@allowed([
  'dev'
  'staging'
  'prod'
])
param environment string

@description('Azure region for resources')
param location string = resourceGroup().location

@description('VM size')
param vmSize string = 'Standard_B2s'

@description('Admin password')
@secure()
param adminPassword string

@description('Number of instances')
@minValue(1)
@maxValue(10)
param instanceCount int = 2

// Use parameters
resource rg 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: 'rg-${environment}'
  location: location
}
```

### Parameter Files (.bicepparam)

```bicep
// parameters/prod.bicepparam
using '../main.bicep'

param environment = 'prod'
param location = 'eastus'
param vmSize = 'Standard_D4s_v3'
param instanceCount = 4
```

---

## Variables

```bicep
// Variables for computed values
var storageName = 'st${environment}${uniqueString(resourceGroup().id)}'
var vnetName = 'vnet-${environment}'
var tags = {
  Environment: environment
  ManagedBy: 'Bicep'
  CreatedDate: '2024-01-01'
}

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: storageName
  location: location
  tags: tags
  // ...
}
```

---

## Modules

### What are Modules?

**Reusable Bicep files** that you can call from other files.

### Creating a Module

```bicep
// modules/storage.bicep
@description('Storage account name')
param name string

@description('Location')
param location string

@description('SKU')
param skuName string = 'Standard_LRS'

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: name
  location: location
  sku: {
    name: skuName
  }
  kind: 'StorageV2'
}

// Output for other modules to use
output storageId string = storageAccount.id
output primaryEndpoint string = storageAccount.properties.primaryEndpoints.blob
```

### Using a Module

```bicep
// main.bicep
param environment string
param location string = resourceGroup().location

// Call the storage module
module storage 'modules/storage.bicep' = {
  name: 'storage-deployment'
  params: {
    name: 'st${environment}${uniqueString(resourceGroup().id)}'
    location: location
    skuName: environment == 'prod' ? 'Standard_GRS' : 'Standard_LRS'
  }
}

// Use output from module
output storageEndpoint string = storage.outputs.primaryEndpoint
```

---

## Conditional Deployment

```bicep
param deployVpn bool = false
param environment string

// Deploy only if condition is true
resource vpnGateway 'Microsoft.Network/virtualNetworkGateways@2023-05-01' = if (deployVpn) {
  name: 'my-vpn-gateway'
  // ...
}

// Ternary operator
var storageSku = environment == 'prod' ? 'Standard_GRS' : 'Standard_LRS'
```

---

## Loops

```bicep
// Deploy multiple storage accounts
param storageNames array = [
  'logs'
  'data'
  'backups'
]

resource storageAccounts 'Microsoft.Storage/storageAccounts@2023-01-01' = [for name in storageNames: {
  name: 'st${name}${uniqueString(resourceGroup().id)}'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}]

// Loop with index
resource subnets 'Microsoft.Network/virtualNetworks/subnets@2023-05-01' = [for (name, i) in subnetNames: {
  name: name
  properties: {
    addressPrefix: '10.0.${i + 1}.0/24'
  }
}]
```

---

## Outputs

```bicep
// Output values for reference
output storageAccountId string = storageAccount.id
output storageAccountName string = storageAccount.name
output webAppUrl string = 'https://${webApp.properties.defaultHostName}'
output subnetIds array = [for (name, i) in subnetNames: vnet.properties.subnets[i].id]
```

---

## Deploying Bicep

```bash
# Deploy to resource group
az deployment group create \
  --resource-group myRG \
  --template-file main.bicep \
  --parameters parameters/prod.bicepparam

# Deploy to subscription (for resource groups, policies)
az deployment sub create \
  --location eastus \
  --template-file main.bicep

# What-if (preview changes – like terraform plan)
az deployment group what-if \
  --resource-group myRG \
  --template-file main.bicep

# Export existing resources to Bicep
az group export --name myRG > exported.json
az bicep decompile --file exported.json
```

---

## Bicep vs Terraform for Azure

| Feature | Bicep | Terraform |
|---------|-------|-----------|
| Scope | Azure only | Multi-cloud |
| State file | No (uses ARM) | Yes (must manage) |
| Language | Bicep DSL | HCL |
| Learning curve | Easy (Azure-native) | Medium |
| Community modules | Azure Verified Modules | Terraform Registry |
| Preview changes | `what-if` | `terraform plan` |
| Drift detection | Limited | Built-in |
| Best for | Azure-only shops | Multi-cloud environments |

---

## Best Practices

1. ✅ Use **modules** for reusable components
2. ✅ Use **parameter files** per environment (dev, prod)
3. ✅ Use `@secure()` for passwords and secrets
4. ✅ Use `uniqueString()` for globally unique names
5. ✅ Always use `what-if` before deploying
6. ✅ Store Bicep files in **Git** (version control)
7. ✅ Use the **VS Code Bicep extension** for intellisense
8. ✅ Use **Azure Verified Modules** when available
9. ✅ Follow **naming conventions** for resources
10. ✅ Add `@description()` to all parameters

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Bicep | Azure-native IaC language (simpler than ARM JSON) |
| Module | Reusable Bicep file |
| Parameter | Input value for your deployment |
| Variable | Computed value within Bicep |
| Output | Values exposed after deployment |
| what-if | Preview changes before deploying |
| @secure() | Mark parameters as sensitive |
| targetScope | Deployment level (resourceGroup, subscription, etc.) |
