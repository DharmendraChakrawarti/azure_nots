# 🏗️ Azure Terraform Interview Q&A

### Q1: What is Terraform and why use it over ARM templates?
**A:** Terraform is a **multi-cloud Infrastructure as Code** tool using HCL. Advantages over ARM:
- **Multi-cloud:** Works with Azure, AWS, GCP (ARM is Azure-only)
- **State management:** Tracks what exists and computes changes
- **Plan before apply:** Preview changes with `terraform plan`
- **Readable:** HCL is much simpler than ARM JSON
- **Community:** Huge module ecosystem

---

### Q2: What is Terraform State and why is it important?
**A:** State is a **JSON file (terraform.tfstate)** that maps your Terraform code to real Azure resources. It's critical because:
- Terraform uses state to know what **already exists**
- Without state, Terraform would try to **recreate everything**
- State contains **sensitive data** (passwords, IPs)
- Must be stored securely (Azure Storage with state locking)

---

### Q3: How do you store Terraform state for a team?
**A:** Use **remote backend** in Azure Storage:
```hcl
backend "azurerm" {
  resource_group_name  = "terraform-state-rg"
  storage_account_name = "tfstate12345"
  container_name       = "tfstate"
  key                  = "prod.terraform.tfstate"
}
```
- Enables **state locking** (prevents concurrent modifications)
- Supports **encryption at rest**
- Accessible by the whole team

---

### Q4: What is the difference between `terraform plan` and `terraform apply`?
**A:**
- **`plan`:** Dry run – shows what will be created, changed, or destroyed. Makes **no changes**
- **`apply`:** Actually executes the changes on Azure
- Always run `plan` first to review changes before `apply`

---

### Q5: What is a Terraform Module?
**A:** A **reusable, self-contained package** of Terraform code:
- Has its own variables, resources, and outputs
- Called from main code with `module` block
- Like a function in programming
- Can be local files or from Terraform Registry

---

### Q6: How do you handle multiple environments (dev, staging, prod)?
**A:** Several approaches:
1. **Workspaces:** `terraform workspace new dev` – same code, different state
2. **Separate directories:** One folder per environment with different `.tfvars`
3. **Terragrunt:** Wrapper tool for managing environments (DRY approach)

Most teams use **separate directories** or **workspaces** with environment-specific `.tfvars` files.

---

### Q7: What is `terraform import` and when do you use it?
**A:** Imports **existing Azure resources** into Terraform state:
```bash
terraform import azurerm_resource_group.example /subscriptions/xxx/resourceGroups/my-rg
```
Use when:
- Resources were created manually (Portal/CLI) and you want to manage them with Terraform
- You must also **write the matching HCL code** – import only updates state

---

### Q8: How do you handle sensitive variables?
**A:**
1. Mark as `sensitive = true` in variable definition
2. Use `terraform.tfvars` (don't commit to Git, add to `.gitignore`)
3. Use **environment variables:** `TF_VAR_password=xxx`
4. Store in **Azure Key Vault** and reference via data source
5. Use **CI/CD secret variables** in pipelines

---

### Q9: What happens when you run `terraform destroy`?
**A:** It destroys **all resources** managed by the current Terraform state. It:
1. Shows a plan of what will be destroyed
2. Asks for confirmation (unless `-auto-approve`)
3. Deletes resources in correct dependency order
4. Updates state file

⚠️ Use with extreme caution in production!

---

### Q10: What is the difference between `count` and `for_each`?
**A:**
- **`count`:** Creates N copies of a resource. References by index (`[0]`, `[1]`). Adding/removing from middle causes issues
- **`for_each`:** Creates resources from a map/set. References by key. More stable – adding/removing doesn't affect others

```hcl
# count (fragile)
resource "azurerm_resource_group" "rg" {
  count    = 3
  name     = "rg-${count.index}"
}

# for_each (recommended)
resource "azurerm_resource_group" "rg" {
  for_each = toset(["dev", "staging", "prod"])
  name     = "rg-${each.key}"
}
```

---

### Q11: How do you handle Terraform drift?
**A:** Drift = someone changed Azure resources **outside Terraform** (e.g., via Portal):
1. Run `terraform plan` – it shows the drift
2. **Option A:** `terraform apply` to revert changes back to code
3. **Option B:** Update code to match current state
4. **Prevent drift:** Use RBAC to restrict Portal access, enforce IaC-only changes

---

### Q12: What is a Data Source in Terraform?
**A:** A way to **read information** about existing resources not managed by your Terraform code:
```hcl
data "azurerm_key_vault" "existing" {
  name                = "my-keyvault"
  resource_group_name = "existing-rg"
}
```
Data sources are read-only – they don't create or modify resources.

---

### Q13: How do you integrate Terraform with Azure DevOps?
**A:**
1. Store Terraform code in **Azure Repos**
2. **Build stage:** `terraform init` → `terraform plan` → save plan as artifact
3. **Deploy stage:** `terraform apply` the saved plan (with environment approval)
4. Use **Service Connection** with Service Principal for authentication
5. Store state in **Azure Storage** backend

---

### Q14: What are Terraform Provisioners and should you use them?
**A:** Provisioners run **scripts on resources** after creation:
- `local-exec`: Run command on your machine
- `remote-exec`: Run command on the created resource (via SSH)
- **Avoid using them** – they're a last resort. Prefer:
  - Cloud-init for VM configuration
  - Azure VM extensions
  - Ansible/Chef for configuration management

---

### Q15: What is `terraform taint` and when would you use it?
**A:** ⚠️ `terraform taint` is deprecated, use `terraform apply -replace`:
```bash
terraform apply -replace="azurerm_linux_virtual_machine.example"
```
Forces **recreation** of a specific resource. Use when:
- A resource is in a bad state
- You need to force-replace (e.g., updated user data script)
- Provisioner needs to re-run
