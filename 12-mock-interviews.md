# Mock Interviews

## Beginner Level Mock Interview

### Interview 1: Junior DevOps / Cloud Engineer

**Interviewer:** Good morning! Thanks for joining. Let's start with an easy one. Tell me about yourself.

**Candidate:**
```
Hello, good morning. My name is [Your Name]. I have 4 years of experience in Linux Administration.

Currently, I work as a Systems Administrator where I manage Linux servers, monitor system performance, and handle troubleshooting. Recently, I started learning Azure Cloud and Terraform to expand my skills into infrastructure automation.

I'm looking for opportunities in DevOps or Cloud Engineering where I can combine my Linux experience with cloud technologies.

That's a brief overview of my background.
```

---

**Interviewer:** Great. Can you explain what DevOps means to you?

**Good Answer:**
```
DevOps is a culture and set of practices that brings together software development and IT operations. The main goal is to deliver software faster and more reliably through automation and collaboration.

In my understanding, it includes:
- Continuous Integration and Deployment (CI/CD)
- Infrastructure as Code
- Automation of manual processes
- Better communication between teams

I am working towards DevOps by learning tools like Terraform and GitHub Actions.
```

**Common Mistake:** Giving a dictionary definition without personal context or understanding.

---

**Interviewer:** How do you check if a Linux server has enough disk space?

**Good Answer:**
```
I use the df command with the human-readable flag:

df -h

This shows disk usage for all mounted filesystems in a readable format like GB instead of bytes.

If I need to find which directories are using the most space, I would use:

du -sh /*

This shows the size of each top-level directory.

For finding large individual files:

find / -type f -size +100M

This finds files larger than 100 megabytes.
```

**Follow-up:** "What would you do if the disk is full?"
**Answer:** "I would identify the largest directories using du, check if old logs need cleanup, verify log rotation is configured, and if it's a production system that genuinely needs more space, I would plan to expand the disk or move data to another location."

---

**Interviewer:** What is the difference between a Git merge and rebase?

**Good Answer:**
```
Merge combines two branches while keeping the history of both. It creates a merge commit and preserves the complete branch history. This is safer for shared branches.

Rebase moves commits to the tip of another branch, rewriting the commit history to create a cleaner, linear history. I only use rebase on local branches that haven't been shared.

For example, when updating my feature branch with latest changes from main, I would rebase. When merging my completed feature into main, I would use merge.
```

---

**Interviewer:** Explain Docker containers versus virtual machines.

**Good Answer:**
```
Virtual machines run a complete operating system and have high resource usage. They are slower to start, taking minutes, and provide complete isolation.

Containers share the host operating system kernel, making them lightweight with low overhead. They start in seconds and provide process-level isolation.

I use containers because they are faster to deploy, use fewer resources, and are easier to manage at scale. The key is that VMs virtualize hardware while containers virtualize operating system processes.
```

---

**Interviewer:** What Azure services have you worked with?

**Good Answer:**
```
I have worked with several Azure services:

Virtual Machines for running Linux and Windows servers, Virtual Networks with multiple subnets and Network Security Groups for controlling traffic, Storage Accounts for storing data with geo-redundant replication, and Key Vault for managing secrets and certificates.

I have also used Terraform to deploy these resources as infrastructure as code rather than through the portal.

I'm currently learning more about Azure Monitor and Application Insights for monitoring and troubleshooting.
```

---

**Interviewer:** Do you have any questions for me?

**Good Questions to Ask:**
```
- What does a typical project look like for someone in this role?
- How does your team handle on-call or production incidents?
- What are the biggest challenges your team is currently facing?
- How do you measure success in this position?
- What opportunities are there for learning and growth?
```

---

## Intermediate Level Mock Interview

### Interview 2: DevOps Engineer

**Interviewer:** Walk me through how you would set up a CI/CD pipeline from scratch for a new web application.

**Good Answer:**
```
I would set up a pipeline with these stages:

First, the trigger would be on every push to the repository and on pull requests.

The build stage would checkout the code, install dependencies, compile or build the application, and run unit tests.

Next, I would add security scanning for dependency vulnerabilities and secrets detection.

Then, deploy to a development environment and run smoke tests to verify basic functionality.

After that, deploy to staging for full integration testing and user acceptance testing.

Finally, for production, I would use either blue-green or rolling deployment depending on the application requirements, with automated rollback if health checks fail.

I would implement this using GitHub Actions or Azure DevOps, with proper secret management and separate configurations for each environment.
```

---

**Interviewer:** Your Terraform apply failed midway through. How do you handle this?

**Good Answer:**
```
I would follow this process:

First, review the error message to understand what went wrong and check the Azure portal to see which resources were partially created.

Then, I have a few options:

Option one is to fix the configuration error if it's a simple issue, run terraform plan to verify, and re-apply.

Option two is to manually remove problematic resources from Azure if they are in a bad state, remove them from state if needed using terraform state rm, and re-apply.

Option three is to use terraform import if a resource exists but is not tracked in state.

For prevention, I always run terraform plan before apply, use smaller modules for easier debugging, and ensure state locking is enabled to prevent concurrent operations.
```

---

**Interviewer:** Explain how you would design a highly available, multi-tier application in Azure.

**Good Answer:**
```
I would design it with these layers:

Network layer with a VNet containing multiple subnets for different tiers - web, application, and database - each with appropriate Network Security Groups.

Compute layer with the web tier behind a public Load Balancer with multiple VMs across availability zones, using auto-scaling. The application tier would use an internal load balancer with stateless application servers.

Database layer with Azure SQL Database configured with geo-replication or read replicas across regions.

For high availability, I would deploy across multiple availability zones within a region, use zone-redundant services where available, and implement health checks at every layer.

For disaster recovery, I would have a secondary region with pilot light or warm standby setup, DNS failover using Traffic Manager, and regular backups with cross-region replication.

Monitoring would include Azure Monitor for infrastructure metrics, Application Insights for application performance, and automated alerts for issues.
```

---

**Interviewer:** How do you handle secrets in a CI/CD pipeline?

**Good Answer:**
```
I never store secrets in code or configuration files. My approach includes:

Using secret management services like Azure Key Vault or AWS Secrets Manager for production secrets, storing pipeline-specific secrets in the CI/CD platform's secret management - like GitHub repository secrets or Azure DevOps variable groups.

Retrieving secrets at runtime rather than build time when possible, using short-lived credentials where supported, and rotating secrets regularly.

In the pipeline, I reference secrets as environment variables that the platform injects at runtime, and I ensure audit logging is enabled for secret access.

The key principle is that secrets should never exist in plain text anywhere in the repository or persistent logs.
```

---

**Interviewer:** What deployment strategy would you choose for a critical e-commerce application, and why?

**Good Answer:**
```
For a critical e-commerce application, I would choose Blue-Green Deployment.

The reason is that e-commerce has zero tolerance for downtime during peak shopping periods, and Blue-Green provides instant rollback capability if issues are detected.

The approach would be to maintain two identical production environments. Deploy the new version to the idle environment, run comprehensive tests including load testing, then switch traffic using the load balancer or DNS. Keep the old environment available for immediate rollback if needed.

The trade-off is higher infrastructure cost for maintaining two environments, but this is justified for critical applications where downtime costs far exceed infrastructure costs.

For the actual switch, I would do it during a low-traffic window with the team on standby, with monitoring dashboards open and rollback procedures documented and tested.
```

---

## Advanced Level Mock Interview

### Interview 3: Senior DevOps / Platform Engineer

**Interviewer:** Design a disaster recovery strategy for a financial services company with strict compliance requirements.

**Good Answer:**
```
For a financial services company, I would design a comprehensive disaster recovery strategy with these components:

First, define strict RTO and RPO targets. RTO of 15 minutes maximum and RPO of 5 minutes maximum for critical systems.

The architecture would use a warm standby approach with a secondary region maintaining a scaled-down version of all critical services. This balances cost with recovery speed requirements.

Data replication would be synchronous for the most critical databases to achieve near-zero data loss, with asynchronous replication for less critical data. All data would be encrypted at rest and in transit, meeting compliance requirements.

The failover process would be automated where possible using DNS failover with health checks, automated database failover, and documented runbooks for manual steps. Regular failover drills would be conducted quarterly.

Compliance considerations include data residency requirements ensuring customer data stays in approved regions, comprehensive audit logging of all DR activities, regular compliance audits and penetration testing, and documented incident response procedures meeting regulatory requirements.

Cost optimization would use reserved instances in the DR region, spot instances for non-critical workloads, and automated scaling down during normal operations.

Testing would include quarterly full DR drills, monthly backup restoration tests, and continuous monitoring of replication lag and system health.
```

---

**Interviewer:** How would you migrate a monolithic application to microservices while maintaining zero downtime?

**Good Answer:**
```
I would approach this migration with a strangler fig pattern, gradually extracting services without disrupting the monolith.

Phase one is identifying bounded contexts within the monolith and selecting a non-critical feature for the first extraction. This reduces risk while proving the approach.

For the extraction process, I would create a new microservice alongside the monolith, implement an API gateway or facade to route requests, gradually migrate functionality while keeping the monolith as fallback, and use feature flags to control the migration.

Database considerations are critical. I would maintain a shared database initially, gradually move to database-per-service with data synchronization during transition, and eventually achieve complete separation.

Zero downtime is maintained through blue-green deployment of each new service, keeping the monolith running during the transition, having rollback capability at each step, and extensive testing in staging before production.

The tools I would use include an API gateway for routing, message queues for async communication between services, distributed tracing for debugging, and feature flags for gradual rollout.

The timeline would be 6-12 months depending on monolith complexity, extracting one service per month after initial setup.
```

---

**Interviewer:** Explain your approach to cost optimization for a large-scale cloud infrastructure.

**Good Answer:**
```
My cost optimization approach has multiple layers:

Right-sizing is the foundation. I would implement continuous monitoring using cloud provider tools like Azure Cost Management or AWS Cost Explorer, automated recommendations from Compute Optimizer, and regular reviews with engineering teams.

Purchase optimization would include reserved instances for predictable workloads targeting 60-70% coverage, savings plans for flexible workloads, spot instances for fault-tolerant workloads like batch processing and CI/CD, and scheduled scaling for development environments to shut down outside business hours.

Storage optimization involves implementing lifecycle policies for moving old data to cheaper tiers, deleting old snapshots and unused resources, using appropriate storage classes, and implementing data retention policies.

Architecture optimization would evaluate serverless options for variable workloads, container orchestration for better resource packing, caching to reduce compute needs, and database right-sizing with read replicas.

Governance would include tagging standards for cost allocation, budget alerts at team and project level, regular cost reviews with stakeholders, and FinOps practices with engineering teams.

Tools I would implement include cloud-native cost management, third-party tools for deeper analysis if needed, custom dashboards for visibility, and automated policy enforcement.

The goal is 30-50% cost reduction while maintaining performance, achieved through a combination of tactical fixes and strategic architecture changes.
```

---

## Azure DevOps Engineer Specific Mock Interview

**Interviewer:** How would you set up Azure infrastructure for a multi-environment web application with proper security isolation?

**Good Answer:**
```
I would structure the infrastructure with these components:

Resource organization would use separate subscriptions for production and non-production if budget allows, or resource groups per environment within a subscription. Consistent naming conventions like rg-app-env-purpose.

Network architecture would include a hub-spoke topology with a shared hub VNet containing shared services like Azure Firewall, and separate spoke VNets per environment with appropriate peering. Each environment has its own address space with non-overlapping CIDR blocks.

Security isolation through Network Security Groups with least-privilege rules on each subnet, Azure Firewall for centralized traffic control, Private Endpoints for PaaS services, and Azure Bastion for secure VM access without public IPs.

Identity and access would use Azure AD groups for role assignments, Managed Identities for applications, Key Vault with access policies per environment, and separate Key Vaults per environment for production isolation.

CI/CD integration through Azure DevOps with service connections per environment, approval gates for production deployments, secrets stored in Azure Key Vault and referenced in pipelines, and infrastructure as code with Terraform or ARM templates.

Monitoring and compliance through Azure Monitor with Log Analytics workspace per environment or centralized with access controls, Azure Security Center for security posture, and diagnostic settings enabled on all resources.
```

---

## Platform Engineer Specific Mock Interview

**Interviewer:** How would you design a self-service platform for developers to deploy applications?

**Good Answer:**
```
I would design a self-service platform with these components:

Developer experience would include a simple interface, either a web portal or CLI tool, for requesting infrastructure. Templated configurations for common patterns like web app, API, or worker. One-click deployment with sensible defaults, and clear documentation with examples.

Behind the scenes, I would use infrastructure as code templates with parameterized configurations, a CI/CD platform to execute deployments, approval workflows for production resources, and cost tracking per team or project.

Platform components would include a service catalog of approved infrastructure options, compute options like Kubernetes namespaces or VM templates, networking with pre-approved subnets and security rules, and observability with logging and monitoring pre-configured.

Governance and security through policy as code to enforce standards, allowed regions and instance types, mandatory tags for cost tracking, and automated security scanning of configurations.

The workflow would be: Developer selects template and provides parameters, platform validates against policies, generates IaC code, creates pull request for review, after approval, deploys to requested environment, and provides access information back to developer.

Tools I would consider include Backstage for the developer portal, Crossplane or Terraform for infrastructure provisioning, ArgoCD or Flux for GitOps, and OPA/Gatekeeper for policy enforcement.

The goal is to give developers speed and autonomy while maintaining security, compliance, and cost control.
```

---

## Evaluation Criteria

After each mock interview, evaluate:

| Criteria | Score (1-5) | Notes |
|----------|-------------|-------|
| Technical Accuracy | | |
| Clarity of Explanation | | |
| Use of Real Examples | | |
| Confidence Level | | |
| Communication Skills | | |
| Handling Follow-ups | | |

**Target Scores Before Real Interviews:**
- Beginner: 3.5+ average
- Intermediate: 4+ average
- Advanced: 4.5+ average

---

## Interview Preparation Checklist

Before your real interview:

- [ ] Practiced self-introduction 10+ times
- [ ] Can explain all projects on resume clearly
- [ ] Prepared 5+ examples of problem-solving
- [ ] Reviewed all weak areas from mock interviews
- [ ] Practiced answers out loud, not just in head
- [ ] Recorded and reviewed at least 3 practice sessions
- [ ] Prepared questions to ask the interviewer
- [ ] Researched the company and role
- [ ] Got good sleep the night before
- [ ] Have water nearby and a comfortable setup

Remember: The interviewer wants you to succeed. They are evaluating if you can do the job and work with the team, not trying to trick you.