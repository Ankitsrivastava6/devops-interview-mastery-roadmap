# Terraform Interview Mastery

## Fundamentals

**Q1: What is Terraform?**

**Answer:**
```
Terraform is an open-source Infrastructure as Code tool by HashiCorp.

It allows you to:
- Define infrastructure in code files
- Create, modify, and delete resources automatically
- Manage infrastructure across multiple cloud providers

I use Terraform to create Azure resources like virtual machines, virtual networks, and storage accounts.
```

---

**Q2: Explain Terraform workflow.**

**Answer:**
```
Terraform workflow has three main commands:

1. terraform init
   - Downloads providers
   - Sets up backend
   - Initializes working directory

2. terraform plan
   - Shows what will be created, modified, or deleted
   - Does not make actual changes
   - Preview before applying

3. terraform apply
   - Creates or modifies resources
   - Updates state file

Optional: terraform destroy
   - Removes all managed resources
```

**Memory Hook:** "IPA" - Init, Plan, Apply

---

**Q3: What are Terraform providers?**

**Answer:**
```
Providers are plugins that Terraform uses to interact with cloud platforms and services.

Examples:
- azurerm: Azure Resource Manager
- aws: Amazon Web Services
- google: Google Cloud
- docker: Docker containers
- kubernetes: Kubernetes clusters

Providers are defined in terraform block:
```
terraform {
  required_providers {
    azurerm = {
      source = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}
```

I mostly work with the azurerm provider for Azure resources.
```

---

## State Files

**Q4: What is the Terraform state file?**

**Answer:**
```
Terraform state file (terraform.tfstate) stores the current state of managed infrastructure.

It contains:
- Resource IDs and attributes
- Mapping between configuration and real resources
- Metadata about the configuration

Purpose:
- Terraform uses it to plan changes
- Tracks what exists vs what should exist
- Enables Terraform to know what needs updating or deleting
```

---

**Q5: Where should you store the state file?**

**Answer:**
```
Best practice: Store state file remotely, never locally.

Reasons:
- Team collaboration
- State locking (prevents conflicts)
- Backup and recovery
- Audit trail

For Azure, I use:
```
terraform {
  backend "azurerm" {
    resource_group_name  = "terraform-state-rg"
    storage_account_name = "terraformstate12345"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}
```

This stores state in Azure Storage with locking enabled.
```

**Common Mistake:** Keeping state file in Git repository. Never do this - state files can contain sensitive information.

---

**Q6: How does state locking work?**

**Answer:**
```
State locking prevents multiple people from running Terraform at the same time on the same state.

When enabled:
- First person runs terraform apply
- State is locked
- Second person trying to run terraform sees: "Error acquiring the state lock"

For Azure backend, locking uses:
- Storage account lease mechanism
- Released automatically when apply completes or fails

Command to force unlock (use carefully):
terraform force-unlock <lock-id>
```

---

## Modules

**Q7: What are Terraform modules?**

**Answer:**
```
Modules are reusable Terraform configurations.

A module is a folder containing:
- main.tf (resources)
- variables.tf (input variables)
- outputs.tf (output values)

Benefits:
- Code reuse across projects
- Easier to maintain
- Consistent infrastructure patterns
- Team collaboration

Example structure:
```
modules/
  ├── virtual-machine/
  │   ├── main.tf
  │   ├── variables.tf
  │   └── outputs.tf
  └── database/
      ├── main.tf
      ├── variables.tf
      └── outputs.tf
```

Usage:
module "web_vm" {
  source = "./modules/virtual-machine"
  vm_name = "web-server"
}
```

---

**Q8: When would you create a module?**

**Answer:**
```
I create modules when:

1. Same infrastructure pattern is used multiple times
   Example: Virtual machine with standard configuration

2. Sharing infrastructure code with team
   Example: Standard network setup for all projects

3. Complex configurations that need simplification
   Example: Multi-tier application deployment

4. Consistent naming and tagging standards
   Example: All resources need specific tags

I would NOT create a module for:
- One-time use resources
- Very simple single resources
- Highly customized configurations
```

---

## Variables and Outputs

**Q9: Explain Terraform variables.**

**Answer:**
```
Variables allow customization of Terraform configurations without changing code.

Types of variables:

1. Input Variables (variables.tf)
```
variable "vm_size" {
  description = "Size of the virtual machine"
  type        = string
  default     = "Standard_B2s"
}

variable "location" {
  description = "Azure region"
  type        = string
}
```

2. Usage:
terraform apply -var="location=eastus" -var="vm_size=Standard_D2s_v3"

3. Variable files:
   - terraform.tfvars (auto-loaded)
   - dev.tfvars, prod.tfvars (environment-specific)
   terraform apply -var-file="prod.tfvars"

I use variables for environment-specific settings like region, VM sizes, and resource names.
```

---

**Q10: What are Terraform outputs?**

**Answer:**
```
Outputs expose values from your Terraform configuration.

Defined in outputs.tf:
```
output "vm_public_ip" {
  description = "Public IP of the virtual machine"
  value       = azurerm_public_ip.main.ip_address
}

output "storage_account_name" {
  value = azurerm_storage_account.main.name
}
```

Use cases:
- Display important values after apply
- Pass values between modules
- Reference in other Terraform configurations

View outputs:
terraform output
terraform output vm_public_ip
```

---

## for_each vs count

**Q11: Explain the difference between count and for_each.**

**Answer:**
```
Both create multiple resource instances, but differently.

count:
- Uses a number to create N instances
- References instances by index (0, 1, 2)
- Adding/removing items in middle causes recreation of all following resources

```
resource "azurerm_network_interface" "main" {
  count = 3
  name  = "nic-${count.index}"
}
```

for_each:
- Uses a map or set of strings
- References instances by key
- Adding/removing items only affects that specific resource
- Better for maintaining state when configuration changes

```
resource "azurerm_network_interface" "main" {
  for_each = toset(["web", "app", "db"])
  name     = "nic-${each.value}"
}
```

I prefer for_each because it is more stable when adding or removing resources.
```

**Memory Hook:** "count = numbers, for_each = names"

---

## Lifecycle and Provisioners

**Q12: Explain Terraform lifecycle meta-argument.**

**Answer:**
```
Lifecycle block controls resource behavior during create, update, and destroy.

Common use cases:

1. create_before_destroy
   - Create new resource before destroying old one
   - Useful for resources that need zero downtime
```
resource "azurerm_virtual_machine" "main" {
  lifecycle {
    create_before_destroy = true
  }
}
```

2. prevent_destroy
   - Prevent accidental deletion of critical resources
   - Terraform will error if you try to destroy
```
resource "azurerm_key_vault" "main" {
  lifecycle {
    prevent_destroy = true
  }
}
```

3. ignore_changes
   - Ignore specific attribute changes
   - Useful when attributes change outside Terraform
```
resource "azurerm_virtual_machine" "main" {
  lifecycle {
    ignore_changes = [
      tags,
    ]
  }
}
```

I use lifecycle blocks carefully and only when necessary.
```

---

**Q13: What are Terraform provisioners?**

**Answer:**
```
Provisioners execute scripts on local or remote machines.

Types:

1. local-exec
   - Runs command on machine running Terraform
```
resource "null_resource" "example" {
  provisioner "local-exec" {
    command = "echo hello"
  }
}
```

2. remote-exec
   - Runs command on remote resource after creation
```
provisioner "remote-exec" {
  inline = [
    "apt-get update",
    "apt-get install -y nginx",
  ]
}
```

When to use:
- Configuration management after resource creation
- Bootstrapping instances
- Running validation scripts

When NOT to use:
- Prefer cloud-init or configuration management tools
- Avoid for long-running operations
- Not for replacing proper IaC practices

I rarely use provisioners, preferring cloud-init scripts and configuration management tools instead.
```

---

## Workspaces

**Q14: What are Terraform workspaces?**

**Answer:**
```
Workspaces allow managing multiple states with the same configuration.

Use cases:
- Different environments (dev, staging, prod)
- Same infrastructure pattern in multiple places
- Testing changes without affecting production

Commands:
```
terraform workspace list          # List workspaces
terraform workspace new dev       # Create workspace
terraform workspace select prod   # Switch workspace
terraform workspace show          # Current workspace
```

Each workspace has separate state file.

When to use workspaces:
- Infrastructure is nearly identical across environments
- Only variable values differ

When NOT to use workspaces:
- Different cloud providers
- Significantly different architecture
- Team prefers separate directories for clarity

I use workspaces for environments that differ only in size and naming, and separate directories for completely different setups.
```

---

## Import

**Q15: How do you import existing resources into Terraform?**

**Answer:**
```
terraform import brings existing resources under Terraform management.

Process:

1. Write the resource configuration in Terraform
```
resource "azurerm_resource_group" "existing" {
  name     = "my-existing-rg"
  location = "East US"
}
```

2. Import the resource
```
terraform import azurerm_resource_group.existing /subscriptions/xxx/resourceGroups/my-existing-rg
```

3. Run terraform plan
   - May show differences due to default values or computed attributes
   - Adjust configuration to match existing resource

4. Apply if needed to update state

Important considerations:
- Import only brings resource into state
- Configuration must match existing resource
- Some attributes cannot be imported (computed values)
- May need to adjust configuration after import

I use import when adopting existing infrastructure into Terraform management.
```

---

## Scenario-Based Questions

**Scenario: "Your Terraform apply failed midway. How do you recover?"**

**Answer:**
```
1. Check what was created:
   - Review the error message
   - Check Azure portal for partial resources

2. Options to fix:

   Option A: Fix the error and re-run
   - Correct the configuration issue
   - Run terraform plan to see pending changes
   - Run terraform apply again

   Option B: Remove problematic resources manually
   - Delete failed resources in Azure
   - Remove from state if needed: terraform state rm <resource>
   - Re-apply

   Option C: Use terraform import for existing resources
   - If resource exists but not in state
   terraform import azurerm_resource_group.main /subscriptions/xxx/resourceGroups/my-rg

3. Prevention:
   - Always run terraform plan first
   - Use smaller modules for easier debugging
   - Enable state locking to prevent conflicts
```

---

**Scenario: "How do you manage different environments (dev, staging, prod)?"**

**Answer:**
```
I use multiple approaches:

Approach 1: Separate directories
```
environments/
  ├── dev/
  │   ├── main.tf
  │   └── terraform.tfvars
  ├── staging/
  └── prod/
```

Approach 2: Separate variable files
```
terraform apply -var-file="dev.tfvars"
terraform apply -var-file="prod.tfvars"
```

Approach 3: Workspaces (for same configuration, different state)
```
terraform workspace new dev
terraform workspace new prod
terraform workspace select prod
terraform apply
```

What I choose depends on how different the environments are. If they differ significantly, I use separate directories. If mostly the same with different sizes, I use variable files.
```

---

**Scenario: "Your team member ran terraform apply and state is now out of sync. How do you fix it?"**

**Answer:**
```
This is a serious issue. Here's my approach:

1. Stop and assess:
   - Don't run more Terraform commands immediately
   - Understand what changes were made outside of Terraform

2. If changes were intentional:
   - Update Terraform configuration to match reality
   - Run terraform plan to see the drift
   - Apply to bring state in sync

3. If changes were accidental:
   - Evaluate if resources need to be kept or removed
   - If keeping: Update configuration and import if needed
   - If removing: Use terraform destroy or manually delete

4. Prevention going forward:
   - Implement state locking (already should be)
   - Add CI/CD approval gates before apply
   - Use branch protection on main branch
   - Regular audits of infrastructure vs Terraform state

5. If state file is corrupted:
   - Restore from backup if using remote backend
   - Worst case: terraform refresh to update state from actual resources
```

---

## Best Practices Summary

```
DO:
- Use remote state with locking
- Version pin providers
- Use modules for reusable code
- Run terraform plan before apply
- Use meaningful resource names
- Store Terraform code in version control
- Use variables for environment differences
- Document with comments when necessary

DON'T:
- Store state files in Git
- Use hardcoded values
- Commit .tfstate files
- Run terraform apply without reviewing plan
- Use provisioners when alternatives exist
- Share state files without locking
- Use count when for_each is more appropriate
```