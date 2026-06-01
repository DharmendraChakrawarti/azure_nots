# 🏗️ Azure Terraform

## What is Terraform?

**In simple words:** Terraform is a tool that lets you **define your infrastructure as code** and deploy it automatically. Instead of clicking in the Azure Portal, you write code to create resources.

> 💡 **Terraform = A blueprint for your infrastructure.** Write what you want, run one command, and Terraform builds it for you.

---

## Why Terraform?

| Benefit | Meaning |
|---------|---------|
| **Infrastructure as Code (IaC)** | Define infrastructure in files, version control it |
| **Declarative** | You describe WHAT you want, not HOW to do it |
| **Multi-cloud** | Works with Azure, AWS, GCP, and 1000+ providers |
| **Repeatable** | Same code creates the same infrastructure every time |
| **State management** | Tracks what exists and what needs to change |
| **Plan before apply** | Preview changes before making them |

### Terraform vs ARM Templates vs Bicep

| Feature | Terraform | ARM Templates | Bicep |
|---------|-----------|--------------|-------|
| Language | HCL | JSON | Bicep DSL |
| Multi-cloud | ✅ | ❌ (Azure only) | ❌ (Azure only) |
| State file | Yes (managed) | No | No |
| Community | Huge | Medium | Growing |
| Learning curve | Medium | High (verbose JSON) | Low |
| Readability | High | Low | High |

---

## Terraform Basics

### Core Workflow

```
Write (.tf files) → terraform init → terraform plan → terraform apply → terraform destroy
```

| Command | What It Does |
|---------|-------------|
| `terraform init` | Initialize project, download providers |
| `terraform plan` | Preview what will change (dry run) |
| `terraform apply` | Create/update resources |
| `terraform destroy` | Delete all resources |
| `terraform fmt` | Format code properly |
| `terraform validate` | Check syntax |
| `terraform state list` | List tracked resources |
| `terraform output` | Show output values |

### File Structure

```
project/
├── main.tf          # Main resources
├── variables.tf     # Input variables
├── outputs.tf       # Output values
├── providers.tf     # Provider configuration
├── terraform.tfvars # Variable values
├── backend.tf       # State storage config
└── modules/         # Reusable modules
    ├── networking/
    └── compute/
```

---

## Azure Provider Configuration

```hcl
# providers.tf
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
  required_version = ">= 1.0"
}

provider "azurerm" {
  features {}
  
  # Authentication options:
  # 1. Azure CLI (az login) – for local dev
  # 2. Service Principal – for CI/CD
  # 3. Managed Identity – for Azure-hosted runners
  
  # subscription_id = "xxxx-xxxx-xxxx"
  # tenant_id       = "xxxx-xxxx-xxxx"
  # client_id       = "xxxx-xxxx-xxxx"  # Service Principal
  # client_secret   = "xxxx"            # Service Principal
}
```

---

## Writing Terraform Code

### Resource Group

```hcl
# main.tf
resource "azurerm_resource_group" "example" {
  name     = "my-resource-group"
  location = "East US"

  tags = {
    Environment = "Production"
    Department  = "Engineering"
  }
}
```

### Virtual Network + Subnet

```hcl
resource "azurerm_virtual_network" "example" {
  name                = "my-vnet"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
}

resource "azurerm_subnet" "web" {
  name                 = "web-subnet"
  resource_group_name  = azurerm_resource_group.example.name
  virtual_network_name = azurerm_virtual_network.example.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

### Virtual Machine

```hcl
resource "azurerm_linux_virtual_machine" "example" {
  name                = "my-vm"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  size                = "Standard_B2s"
  admin_username      = "azureuser"

  admin_ssh_key {
    username   = "azureuser"
    public_key = file("~/.ssh/id_rsa.pub")
  }

  network_interface_ids = [azurerm_network_interface.example.id]

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }

  tags = {
    Environment = "Dev"
  }
}
```

---

## Variables

```hcl
# variables.tf
variable "resource_group_name" {
  description = "Name of the resource group"
  type        = string
  default     = "my-rg"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "East US"
}

variable "vm_size" {
  description = "Size of the VM"
  type        = string
  default     = "Standard_B2s"
  
  validation {
    condition     = contains(["Standard_B2s", "Standard_D2s_v3", "Standard_D4s_v3"], var.vm_size)
    error_message = "VM size must be B2s, D2s_v3, or D4s_v3."
  }
}

variable "environment" {
  description = "Environment name"
  type        = string
}

variable "tags" {
  description = "Tags for resources"
  type        = map(string)
  default = {
    ManagedBy = "Terraform"
  }
}
```

```hcl
# terraform.tfvars
resource_group_name = "prod-rg"
location            = "West Europe"
vm_size             = "Standard_D2s_v3"
environment         = "production"
```

---

## Outputs

```hcl
# outputs.tf
output "resource_group_id" {
  description = "The ID of the resource group"
  value       = azurerm_resource_group.example.id
}

output "vm_public_ip" {
  description = "Public IP of the VM"
  value       = azurerm_public_ip.example.ip_address
}

output "vnet_id" {
  description = "VNet ID"
  value       = azurerm_virtual_network.example.id
}
```

---

## State Management

### What is Terraform State?

A **file (terraform.tfstate)** that tracks what resources Terraform has created. It's the **source of truth**.

> ⚠️ **Never lose the state file!** Without it, Terraform doesn't know what exists.

### Remote State (Azure Backend)

Store state in Azure Storage (recommended for teams):

```hcl
# backend.tf
terraform {
  backend "azurerm" {
    resource_group_name  = "terraform-state-rg"
    storage_account_name = "tfstatestorage123"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}
```

### State Commands

```bash
# List all resources in state
terraform state list

# Show details of a specific resource
terraform state show azurerm_resource_group.example

# Remove a resource from state (doesn't delete it)
terraform state rm azurerm_resource_group.example

# Move a resource in state (after refactoring)
terraform state mv azurerm_resource_group.old azurerm_resource_group.new

# Import existing resource into state
terraform import azurerm_resource_group.example /subscriptions/xxx/resourceGroups/my-rg
```

---

## Modules

### What is a Module?

A **reusable package** of Terraform code. Like a function in programming.

> 💡 **Module = Write once, use many times.**

### Creating a Module

```
modules/
└── vm/
    ├── main.tf       # VM resources
    ├── variables.tf  # Input variables
    └── outputs.tf    # Output values
```

```hcl
# modules/vm/main.tf
resource "azurerm_linux_virtual_machine" "vm" {
  name                = var.vm_name
  resource_group_name = var.resource_group_name
  location            = var.location
  size                = var.vm_size
  # ... rest of config
}
```

### Using a Module

```hcl
# main.tf
module "web_vm" {
  source              = "./modules/vm"
  vm_name             = "web-server"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  vm_size             = "Standard_B2s"
}

module "api_vm" {
  source              = "./modules/vm"
  vm_name             = "api-server"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  vm_size             = "Standard_D2s_v3"
}
```

---

## Data Sources

**Read existing resources** (not managed by Terraform):

```hcl
# Read an existing resource group
data "azurerm_resource_group" "existing" {
  name = "existing-rg"
}

# Read an existing Key Vault
data "azurerm_key_vault" "existing" {
  name                = "my-keyvault"
  resource_group_name = "existing-rg"
}

# Use data source in resources
resource "azurerm_virtual_network" "example" {
  resource_group_name = data.azurerm_resource_group.existing.name
  location            = data.azurerm_resource_group.existing.location
  # ...
}
```

---

## Workspaces

Manage **multiple environments** with the same code:

```bash
# Create workspaces
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod

# Switch workspace
terraform workspace select prod

# List workspaces
terraform workspace list
```

```hcl
# Use workspace name in code
resource "azurerm_resource_group" "example" {
  name = "rg-${terraform.workspace}"
  # dev → rg-dev, prod → rg-prod
}
```

---

## Terraform in CI/CD

```yaml
# Azure DevOps Pipeline
stages:
  - stage: Plan
    jobs:
      - job: TerraformPlan
        steps:
          - script: terraform init
          - script: terraform plan -out=tfplan
          - publish: tfplan

  - stage: Apply
    dependsOn: Plan
    jobs:
      - deployment: TerraformApply
        environment: 'production'
        strategy:
          runOnce:
            deploy:
              steps:
                - script: terraform apply tfplan
```

---

## Best Practices

1. ✅ **Remote state** in Azure Storage with state locking
2. ✅ Use **modules** for reusable components
3. ✅ Use **variables** – never hardcode values
4. ✅ Run `terraform plan` before every `terraform apply`
5. ✅ Use **workspaces** or separate directories for environments
6. ✅ Store Terraform code in **Git** (version control)
7. ✅ Use **consistent naming conventions**
8. ✅ Pin **provider versions** to avoid breaking changes
9. ✅ Use `terraform fmt` and `terraform validate` in CI/CD
10. ✅ Never commit `terraform.tfstate` or `.tfvars` with secrets to Git

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Terraform | Infrastructure as Code tool (multi-cloud) |
| HCL | HashiCorp Configuration Language (Terraform's syntax) |
| Provider | Plugin to interact with a cloud (azurerm for Azure) |
| State | File tracking what Terraform has created |
| Module | Reusable package of Terraform code |
| Plan | Preview changes before applying |
| Apply | Create/update resources |
| Workspace | Manage multiple environments with same code |
| Data Source | Read existing resources not managed by Terraform |
