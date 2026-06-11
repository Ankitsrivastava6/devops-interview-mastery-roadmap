# Azure Cloud Interview Mastery

## Resource Groups

**Q1: What is an Azure Resource Group?**

**Answer:**
```
A Resource Group is a container that holds related Azure resources.

Purpose:
- Organize resources by application, environment, or team
- Apply access control (RBAC) at group level
- Manage lifecycle (delete all resources at once)
- Track costs for a group of resources

Best practices:
- One resource group per environment (dev, staging, prod)
- One resource group per application
- Consistent naming: rg-appname-environment

Example:
```
rg-webapp-prod
rg-webapp-staging
rg-webapp-dev
```

I always use resource groups to organize my Azure deployments and manage permissions.
```

---

## Virtual Networks

**Q2: Explain Azure Virtual Network (VNet).**

**Answer:**
```
VNet is a private network in Azure where resources communicate securely.

Key components:

1. Address Space
   - CIDR range for the VNet
   - Example: 10.0.0.0/16

2. Subnets
   - Segments within VNet
   - Resources deployed into subnets
   - Example: 10.0.1.0/24 for web servers

3. Network Security Groups (NSGs)
   - Firewall rules for subnets or NICs
   - Allow/deny specific traffic

4. Route Tables
   - Control traffic routing
   - Custom routes for specific needs

I create VNets with separate subnets for different tiers (web, app, database) and use NSGs to control traffic between them.
```

---

**Q3: What is the difference between NSG and Application Security Group?**

**Answer:**
```
Network Security Group (NSG):
- Collection of security rules
- Applied to subnets or network interfaces
- Defines allow/deny rules based on IP, port, protocol

Application Security Group (ASG):
- Group of VMs based on application function
- Simplifies NSG rule management
- Instead of IP addresses, use ASG names in rules

Example:

Without ASG:
- Rule: Allow web VMs (10.0.1.4, 10.0.1.5, 10.0.1.6) to access database

With ASG:
- Create ASG: "web-servers"
- Add web VMs to this ASG
- Rule: Allow "web-servers" ASG to access database

ASGs make rules easier to manage when VMs change.
```

---

## Load Balancers

**Q4: Explain Azure Load Balancer.**

**Answer:**
```
Azure Load Balancer distributes traffic across multiple VMs.

Types:

1. Public Load Balancer
   - Has public IP
   - Distributes internet traffic to VMs
   - Example: Web servers behind load balancer

2. Internal Load Balancer
   - No public IP
   - Distributes traffic within VNet
   - Example: App tier load balancing

Key features:
- Layer 4 (TCP, UDP) load balancing
- Health probes to detect unhealthy VMs
- Session persistence
- Port forwarding

SKU options:
- Basic (free, limited features)
- Standard (recommended, zone redundant, SLA)

I use Standard SKU Load Balancer for production workloads.
```

---

## Azure Bastion

**Q5: What is Azure Bastion?**

**Answer:**
```
Azure Bastion provides secure RDP and SSH access to VMs without exposing them to internet.

How it works:
- Deployed in a dedicated subnet (AzureBastionSubnet)
- Uses browser-based RDP/SSH
- No public IP needed on target VMs
- Access via Azure portal

Benefits:
- No need to expose VMs to internet
- Centralized secure access
- Audit logging
- No VPN required

Alternative without Bastion:
- VM needs public IP
- Open port 22/3389 to internet (security risk)
- Manage SSH keys or passwords separately

I use Azure Bastion for secure access to VMs in production environments.
```

---

## Storage Accounts

**Q6: Explain Azure Storage Account types.**

**Answer:**
```
Storage account types:

1. Standard general-purpose v2
   - Most commonly used
   - Supports blobs, files, queues, tables
   - Pay-as-you-go pricing

2. Premium block blobs
   - For high-performance workloads
   - Low latency, high throughput
   - More expensive

3. Premium file shares
   - For file storage needing high performance
   - SMB and NFS protocols

4. Premium page blobs
   - For random I/O workloads
   - Used by VMs for OS disks

Replication options:
- LRS (Locally-redundant): 3 copies in one datacenter
- ZRS (Zone-redundant): 3 copies across availability zones
- GRS (Geo-redundant): 6 copies across regions
- RA-GRS: GRS with read access to secondary

For Terraform state files, I use Standard v2 with GRS.
```

---

## Azure Key Vault

**Q7: What is Azure Key Vault?**

**Answer:**
```
Azure Key Vault securely stores secrets, keys, and certificates.

What it stores:
- Secrets: passwords, connection strings, API keys
- Keys: encryption keys for data protection
- Certificates: SSL/TLS certificates

Access control:
- Azure AD authentication
- RBAC or access policies
- Audit logging for all access

Benefits:
- Centralized secret management
- No secrets in code
- Automatic rotation support
- HSM-backed keys for compliance

Access from applications:
- Managed Identity (recommended)
- Service Principal

I store database passwords and API keys in Key Vault, never in code or configuration files.
```

---

## Azure Monitor

**Q8: What is Azure Monitor?**

**Answer:**
```
Azure Monitor collects and analyzes telemetry data from Azure resources.

Components:

1. Metrics
   - Numerical data about resources
   - CPU, memory, disk usage
   - Real-time visualization

2. Logs
   - Text data from resources and applications
   - Stored in Log Analytics workspace
   - Query with KQL (Kusto Query Language)

3. Alerts
   - Notifications based on metrics or logs
   - Email, SMS, webhook, ITSM integration

4. Dashboards
   - Visual representation of metrics
   - Custom views for teams

5. Application Insights
   - Application performance monitoring
   - Request rates, response times, exceptions

I use Azure Monitor to track system health, set up alerts for issues, and investigate problems using logs.
```

---

## Virtual Machines

**Q9: Explain Azure VM sizing and types.**

**Answer:**
```
VM sizes are optimized for different workloads:

General Purpose (B, D series):
- Balanced CPU and memory
- Web servers, small databases
- Example: Standard_B2s (2 vCPU, 4GB RAM)

Compute Optimized (F series):
- High CPU, lower memory
- Batch processing, gaming
- Example: Standard_F2s_v2

Memory Optimized (E, M series):
- High memory, moderate CPU
- Large databases, caching
- Example: Standard_E4_v3

Storage Optimized (L series):
- High disk throughput
- Big data, data warehousing
- Example: Standard_L8s_v2

GPU (N series):
- Graphics workloads
- ML, video rendering

Considerations when choosing:
- Workload requirements
- Budget constraints
- Scalability needs
- Regional availability

I start with General Purpose and scale based on monitoring data.
```

---

## Scenario-Based Questions

**Scenario: "Design a secure web application architecture in Azure."**

**Answer:**
```
Architecture components:

1. Network Design:
   - VNet with address space 10.0.0.0/16
   - Subnets:
     * Gateway: 10.0.0.0/24 (for VPN/ExpressRoute)
     * AzureBastionSubnet: 10.0.1.0/26
     * Web tier: 10.0.2.0/24
     * App tier: 10.0.3.0/24
     * Database tier: 10.0.4.0/24

2. Security:
   - NSGs on each subnet with least-privilege rules
   - Web NSG: Allow 443 from internet, 443 to app tier
   - App NSG: Allow 443 from web tier only
   - DB NSG: Allow 1433 from app tier only
   - Azure Bastion for VM access

3. Application:
   - Load Balancer (public) → Web tier VMs
   - Internal Load Balancer → App tier
   - Azure SQL Database or VMs for database

4. Data Protection:
   - Azure Key Vault for secrets
   - Encryption at rest enabled
   - Private Endpoints for Key Vault and Storage

5. Monitoring:
   - Azure Monitor and Log Analytics
   - Application Insights for application metrics
```

---

**Scenario: "Your application is slow. How do you troubleshoot in Azure?"**

**Answer:**
```
Investigation approach:

1. Check VM performance:
   - Azure Monitor metrics for CPU, memory, disk
   - Identify bottlenecks

2. Check Application Insights:
   - Request duration and failure rates
   - Dependency performance
   - Exception details

3. Check database performance:
   - Query performance insights
   - Connection pool exhaustion
   - Slow query logs

4. Check network:
   - NSG flow logs for blocked traffic
   - Application Gateway logs for routing issues
   - DNS resolution problems

5. Check dependencies:
   - External API response times
   - Storage account performance
   - Cache hit rates

6. Tools to use:
   - Azure Monitor workbooks for visualization
   - Log Analytics queries for detailed analysis
   - Application Map for dependency view

Common fixes:
- Scale up VM size
- Add read replicas for database
- Implement caching
- Optimize queries
- Add CDN for static content
```

---

## Azure Services Quick Reference

```
Compute:
- Virtual Machines: IaaS compute
- App Service: PaaS web hosting
- Azure Functions: Serverless compute
- AKS: Kubernetes orchestration
- Container Instances: Simple container hosting

Networking:
- Virtual Network: Private network
- Load Balancer: Layer 4 traffic distribution
- Application Gateway: Layer 7 load balancing + WAF
- Azure Front Door: Global load balancing + CDN
- VPN Gateway: Site-to-site VPN
- ExpressRoute: Private connection
- Azure Bastion: Secure VM access
- Private Link: Private endpoint access

Storage:
- Storage Accounts: Blobs, files, queues, tables
- Azure Files: Managed file shares
- Azure Disk: VM disks
- Azure Backup: Backup service
- Azure Site Recovery: Disaster recovery

Database:
- Azure SQL Database: Managed SQL
- Azure Database for MySQL/PostgreSQL: Open source
- Cosmos DB: NoSQL, globally distributed
- Redis Cache: In-memory cache

Security & Identity:
- Azure AD: Identity management
- Key Vault: Secrets and keys
- Azure Firewall: Network firewall
- WAF: Web application firewall
- Security Center: Security posture management

Monitoring:
- Azure Monitor: Metrics and logs
- Application Insights: APM
- Log Analytics: Log querying
- Alerts: Notifications

DevOps:
- Azure DevOps: CI/CD platform
- Azure Repos: Git repositories
- Azure Pipelines: Build and release
- Azure Artifacts: Package management
```