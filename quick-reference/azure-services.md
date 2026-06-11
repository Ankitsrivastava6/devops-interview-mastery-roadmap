# Azure Services Quick Reference

## Compute
```
VM              Virtual Machine (IaaS)
App Service     Web hosting (PaaS)
Functions       Serverless compute
AKS             Kubernetes orchestration
Container Instances  Simple container hosting
```

## Networking
```
VNet            Virtual Network (private)
Subnet          Network segment
NSG             Network Security Group (firewall)
Load Balancer   Traffic distribution (L4)
App Gateway     Layer 7 load balancing + WAF
Bastion         Secure VM access (no public IP)
Private Link    Private endpoint access
```

## Storage
```
Storage Account     Blobs, files, queues, tables
Disk                VM disks (OS, data)
Files               Managed file shares
```

## Database
```
SQL Database        Managed SQL Server
Cosmos DB           NoSQL, globally distributed
Redis Cache         In-memory cache
```

## Security & Identity
```
Key Vault           Secrets, keys, certificates
Azure AD            Identity management
Security Center     Security posture
```

## Monitoring
```
Azure Monitor       Metrics and logs
Log Analytics       Log querying (KQL)
App Insights        Application performance
```

## Quick Comparison (Azure vs AWS)
```
Azure              AWS
-----              ---
VM                 EC2
VNet               VPC
NSG                Security Groups
Load Balancer      ELB/ALB
Storage Account    S3
SQL Database       RDS
Key Vault          Secrets Manager
Azure AD           IAM
Azure Monitor      CloudWatch
```

## Memory Hooks
- **VNet** = Your private network
- **NSG** = Firewall rules
- **Key Vault** = Password manager
- **Bastion** = Secure back door
- **Resource Group** = Folder for related items

## Naming Convention
```
rg-appname-environment
Example: rg-webapp-prod
```

## Best Practices
- ✅ One RG per environment
- ✅ NSGs on every subnet
- ✅ Key Vault for all secrets
- ✅ Private Endpoints for PaaS
- ✅ Monitor everything
- ❌ No public IPs on VMs
- ❌ No secrets in code