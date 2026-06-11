# Terraform Quick Reference

## Core Workflow (IPA)
```
terraform init      # Initialize (download providers)
terraform plan      # Preview changes
terraform apply     # Deploy changes
terraform destroy   # Remove all
```

## State Management
```
terraform state list              # List resources
terraform state show res.name     # Show details
terraform state rm res.name       # Remove from state
terraform import res.name id      # Import existing
```

## Workspaces
```
terraform workspace list          # Show workspaces
terraform workspace new dev       # Create new
terraform workspace select prod   # Switch
```

## Common Patterns
```
# Create multiple resources
for_each = toset(["web", "app", "db"])  # By name (preferred)
count = 3                               # By index

# Remote backend (Azure)
terraform {
  backend "azurerm" {
    resource_group_name  = "tf-state-rg"
    storage_account_name = "tfstate12345"
    container_name       = "tfstate"
    key                  = "prod.tfstate"
  }
}
```

## Variable Files
```
terraform apply -var="region=eastus"
terraform apply -var-file="dev.tfvars"
terraform apply -var-file="prod.tfvars"
```

## Memory Hooks
- **IPA** = Init, Plan, Apply (like the drink)
- **count** = Numbers (indexed)
- **for_each** = Names (keyed, preferred)
- **State** = Database of what exists

## Best Practices
- ✅ Remote state with locking
- ✅ Version pin providers
- ✅ Use modules for reuse
- ✅ Plan before apply
- ❌ Never commit .tfstate files
- ❌ No hardcoded values
- ❌ Don't share state without locking