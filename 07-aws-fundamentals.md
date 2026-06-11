# AWS Fundamentals for Interviews

## Core Services Comparison (Azure vs AWS)

| Azure Service | AWS Service | Purpose |
|---------------|-------------|---------|
| Virtual Machines | EC2 | Compute instances |
| Virtual Network | VPC | Private network |
| NSG | Security Groups / NACL | Firewall rules |
| Load Balancer | ELB / ALB / NLB | Traffic distribution |
| Resource Group | Tags + Resource Groups | Resource organization |
| Storage Account | S3 | Object storage |
| Azure SQL | RDS | Managed database |
| Azure Monitor | CloudWatch | Monitoring |
| Key Vault | Secrets Manager / KMS | Secrets and keys |
| Azure AD | IAM | Identity and access |
| Azure DevOps | CodePipeline / CodeBuild | CI/CD |
| Azure DNS | Route 53 | DNS management |
| App Service | Elastic Beanstalk | PaaS hosting |
| Functions | Lambda | Serverless compute |
| AKS | EKS | Kubernetes |
| Cosmos DB | DynamoDB | NoSQL database |
| Redis Cache | ElastiCache | In-memory cache |
| Application Gateway | ALB + WAF | Layer 7 load balancing |
| Azure Front Door | CloudFront | CDN |
| VPN Gateway | Site-to-Site VPN | VPN connection |
| ExpressRoute | Direct Connect | Private connection |
| Azure Backup | AWS Backup | Backup service |
| Site Recovery | Elastic Disaster Recovery | DR |

---

## Key AWS Services

**Q1: What is an EC2 instance?**

**Answer:**
```
EC2 (Elastic Compute Cloud) provides virtual servers in AWS.

Key concepts:

Instance Types:
- Categorize by use case (compute, memory, storage optimized)
- Example: t3.micro (free tier), m5.large, c5.xlarge

AMI (Amazon Machine Image):
- Template for launching instances
- Contains OS and pre-installed software

Key Pair:
- SSH key for Linux instance access
- Password or RDP for Windows

Security Groups:
- Virtual firewall for instances
- Stateful (return traffic automatically allowed)

I use EC2 instances similar to Azure VMs, choosing instance types based on workload requirements.
```

---

**Q2: Explain AWS VPC.**

**Answer:**
```
VPC (Virtual Private Cloud) is an isolated network in AWS.

Components:

1. CIDR Block
   - IP address range for VPC
   - Example: 10.0.0.0/16

2. Subnets
   - Segments within VPC
   - Public subnets (have internet route)
   - Private subnets (no direct internet)

3. Internet Gateway
   - Connects VPC to internet
   - Attached to public subnets

4. NAT Gateway
   - Allows private subnet instances to reach internet
   - One-way: outbound only

5. Route Tables
   - Control traffic routing
   - Public: 0.0.0.0/0 → Internet Gateway
   - Private: 0.0.0.0/0 → NAT Gateway

6. Security Groups & NACLs
   - Security Groups: instance-level, stateful
   - NACLs: subnet-level, stateless

Similar to Azure VNet but with some architectural differences.
```

---

**Q3: What is an IAM role?**

**Answer:**
```
IAM Role is an identity with permissions that can be assumed by services or users.

Key differences from IAM User:
- No username/password
- Temporary credentials
- Can be assumed by multiple entities

Use cases:
- EC2 instance accessing S3 (instance profile)
- Lambda function accessing DynamoDB
- Cross-account access

Creating role:
1. Select trusted entity (who can assume role)
2. Attach permissions policies
3. Add trust policy

Example trust policy:
```
{
  "Effect": "Allow",
  "Principal": {"Service": "ec2.amazonaws.com"},
  "Action": "sts:AssumeRole"
}
```

I use IAM roles for applications running on EC2 to access other AWS services without storing credentials.
```

---

**Q4: Explain S3 storage classes.**

**Answer:**
```
S3 storage classes balance cost and access frequency:

1. S3 Standard
   - Frequently accessed data
   - High durability and availability
   - Most expensive

2. S3 Intelligent-Tiering
   - Automatically moves data between tiers
   - No retrieval fees
   - Good for unknown access patterns

3. S3 Standard-IA (Infrequent Access)
   - Less frequently accessed
   - Lower storage cost, retrieval fees apply
   - Minimum 30-day storage

4. S3 One Zone-IA
   - Like Standard-IA but in single AZ
   - Lower cost, less durability

5. S3 Glacier
   - Long-term archive
   - Retrieval takes minutes to hours
   - Very low cost

6. S3 Glacier Deep Archive
   - Longest-term retention
   - Retrieval takes 12+ hours
   - Lowest cost

I use Standard for active data, Standard-IA for backups, and Glacier for long-term archives.
```

---

**Q5: What is Auto Scaling?**

**Answer:**
```
Auto Scaling automatically adjusts compute capacity based on demand.

Components:

1. Launch Configuration / Launch Template
   - Defines instance configuration
   - AMI, instance type, security groups, user data

2. Auto Scaling Group (ASG)
   - Collection of EC2 instances
   - Manages scaling policies
   - Health checks and replacement

3. Scaling Policies
   - Target tracking: Maintain specific metric (CPU at 50%)
   - Step scaling: Add/remove instances based on alarms
   - Scheduled scaling: Scale at specific times

4. Scaling Types
   - Dynamic: Responds to metrics
   - Predictive: Uses ML to forecast demand
   - Scheduled: Time-based scaling

Benefits:
- Handle traffic spikes automatically
- Reduce costs during low demand
- Maintain performance

Similar to Azure Virtual Machine Scale Sets.
```

---

**Q6: Explain Route 53 routing policies.**

**Answer:**
```
Route 53 offers multiple routing policies:

1. Simple Routing
   - Single resource for domain
   - Basic DNS resolution

2. Weighted Routing
   - Distribute traffic by percentage
   - Blue-green deployments
   - A/B testing

3. Latency Routing
   - Route to lowest latency region
   - Multi-region active-active

4. Failover Routing
   - Primary and secondary resources
   - Automatic failover on health check failure

5. Geolocation Routing
   - Route based on user location
   - Compliance requirements
   - Localized content

6. Geoproximity Routing
   - Route based on geographic location
   - Shift traffic gradually between resources

7. Multivalue Answer Routing
   - Return multiple values for load balancing
   - DNS-based load balancing

I use weighted routing for gradual deployments and failover routing for disaster recovery.
```

---

**Q7: What are Security Groups vs Network ACLs?**

**Answer:**
```
Security Groups:
- Instance-level firewall
- Stateful (return traffic automatically allowed)
- Allow rules only (no explicit deny)
- Applied to instances
- Changes take effect immediately

Network ACLs (NACLs):
- Subnet-level firewall
- Stateless (must explicitly allow return traffic)
- Support allow and deny rules
- Applied to subnets
- Changes are immediate but processed in order

Key differences:
- Security Groups are easier (stateful)
- NACLs provide an additional layer of protection
- NACLs can explicitly deny traffic
- NACLs processed in numbered order (lowest first)

Best practice: Use Security Groups for primary protection, NACLs for broad subnet-level rules.

Similar to:
- Security Groups ≈ Azure NSGs
- NACLs ≈ No direct equivalent in Azure (more like traditional firewalls)
```

---

## Common AWS Interview Questions

**Q: "How would you migrate an on-premises application to AWS?"**

**Answer:**
```
Migration approach (6 R's strategy):

1. Rehost (Lift and Shift)
   - Move VMs to EC2 with minimal changes
   - Fastest migration method
   - Good for legacy applications

2. Replatform (Lift, Tinker, Shift)
   - Optimize during migration
   - Example: Use RDS instead of self-managed database
   - Moderate effort, moderate benefit

3. Refactor/Re-architect
   - Reimagine application using cloud-native features
   - Microservices, serverless, containers
   - Highest effort, highest long-term benefit

4. Repurchase
   - Move to SaaS solution
   - Replace with vendor product
   - Example: Move email to Microsoft 365

5. Retain
   - Keep on-premises for now
   - Hybrid approach
   - Compliance or latency requirements

6. Retire
   - Decommission unused applications
   - Reduce migration scope

Process:
- Assess current architecture
- Choose migration strategy per application
- Pilot with non-critical app
- Migrate in phases
- Optimize after migration
```

---

**Q: "Explain your approach to cost optimization on AWS."**

**Answer:**
```
Cost optimization strategies:

1. Right Sizing
   - Monitor CloudWatch metrics
   - Use AWS Compute Optimizer recommendations
   - Downsize oversized instances

2. Purchase Options
   - On-Demand: Pay per hour, no commitment
   - Reserved Instances: 1-3 year commitment, 30-75% savings
   - Savings Plans: Flexible commitment, similar savings
   - Spot Instances: Up to 90% discount, for fault-tolerant workloads

3. Storage Optimization
   - Move old data to cheaper storage classes
   - Delete old snapshots and AMIs
   - Use S3 lifecycle policies

4. Architecture Changes
   - Serverless for variable workloads
   - Auto Scaling for demand-based capacity
   - Spot instances for batch processing

5. Monitoring and Governance
   - AWS Cost Explorer for analysis
   - Set budgets and alerts
   - Tag resources for cost allocation
   - Regular cost reviews

6. Tools
   - AWS Trusted Advisor for recommendations
   - AWS Cost and Usage Report
   - Third-party tools for deeper analysis

Example: Reserved Instances for production databases, Spot for CI/CD runners, right-size development environments.
```

---

## AWS Services Quick Reference

```
Compute:
- EC2: Virtual servers
- Lambda: Serverless functions
- ECS: Container orchestration
- EKS: Managed Kubernetes
- Elastic Beanstalk: PaaS platform
- Lightsail: Simple VPS

Storage:
- S3: Object storage
- EBS: Block storage for EC2
- EFS: Shared file storage
- Glacier: Archive storage
- Storage Gateway: Hybrid storage

Database:
- RDS: Managed relational databases
- DynamoDB: NoSQL database
- ElastiCache: In-memory cache
- Redshift: Data warehouse
- Neptune: Graph database

Networking:
- VPC: Virtual private cloud
- Route 53: DNS
- CloudFront: CDN
- API Gateway: API management
- Direct Connect: Private connection
- VPN: Virtual private network

Security:
- IAM: Identity and access
- KMS: Key management
- Secrets Manager: Secret storage
- WAF: Web application firewall
- Shield: DDoS protection
- GuardDuty: Threat detection

Monitoring:
- CloudWatch: Metrics and logs
- X-Ray: Distributed tracing
- CloudTrail: API logging
- Config: Resource configuration

Migration:
- Migration Hub: Central migration tracking
- Application Discovery Service: Discover on-premises apps
- Server Migration Service: Rehost VMs
- Database Migration Service: Database migration
```