# System Design and Architecture

## High Availability

**Q: How do you design a highly available application?**

**Answer:**
```
High Availability Principles:

1. Eliminate Single Points of Failure
   - Multiple instances across Availability Zones
   - Load balancer in front
   - Database with failover (read replicas, Always On)

2. Redundancy at Every Layer
   Web Tier:
   - Multiple VMs in different AZs
   - Auto Scaling Group
   - Health checks and automatic replacement

   App Tier:
   - Stateless application design
   - Session state in Redis/cache, not on server
   - Multiple instances

   Database Tier:
   - Primary + Secondary replicas
   - Automatic failover capability
   - Regular backups

3. Geographic Distribution (Disaster Recovery)
   - Active-active or active-passive across regions
   - DNS failover with Traffic Manager/Route 53
   - Replicated data across regions

4. Monitoring and Alerting
   - Health checks at every layer
   - Automated alerts for failures
   - Runbooks for incident response

Target: 99.9% uptime (8.7 hours downtime/year) or higher
```

---

## Disaster Recovery

**Q: Explain your Disaster Recovery strategy.**

**Answer:**
```
Disaster Recovery Components:

1. RTO (Recovery Time Objective)
   - Maximum acceptable downtime
   - Example: Restore service within 4 hours

2. RPO (Recovery Point Objective)
   - Maximum acceptable data loss
   - Example: Lose no more than 1 hour of data

3. DR Strategies (in order of cost):

   Backup and Restore:
   - Lowest cost
   - RTO: Hours to days
   - RPO: Hours to days
   - Regular backups to secondary region

   Pilot Light:
   - Core infrastructure running in DR region
   - RTO: Minutes to hours
   - RPO: Minutes
   - Scale up when disaster occurs

   Warm Standby:
   - Scaled-down version running in DR region
   - RTO: Minutes
   - RPO: Near zero
   - Scale up to full capacity on disaster

   Multi-Site Active/Active:
   - Full capacity running in multiple regions
   - RTO: Seconds
   - RPO: Zero
   - Highest cost

I recommend Pilot Light for most applications - good balance of cost and recovery speed.
```

---

## Cost Optimization

**Q: How do you optimize cloud costs?**

**Answer:**
```
Cost Optimization Strategies:

1. Right-Sizing
   - Monitor actual resource usage
   - Downgrade oversized VMs
   - Use auto-scaling based on load

2. Reserved Instances / Savings Plans
   - Commit to 1-3 year usage
   - 30-60% discount vs on-demand
   - Good for predictable workloads

3. Spot / Low-Priority VMs
   - Up to 90% discount
   - For fault-tolerant, flexible workloads
   - Azure: Spot VMs, AWS: Spot Instances

4. Storage Optimization
   - Move old data to cool/archive tiers
   - Delete unused snapshots and disks
   - Use lifecycle policies

5. Architecture Changes
   - Serverless for variable workloads
   - Use PaaS instead of IaaS when possible
   - Container orchestration for efficient packing

6. Monitoring and Governance
   - Set budgets and alerts
   - Tag resources for cost tracking
   - Regular cost reviews

Example: Development VMs running 24/7 can be shut down after hours, saving 65% cost.
```

---

## Scalability

**Q: How do you design a scalable web application?**

**Answer:**
```
Scalability Design Principles:

1. Stateless Application Design
   - No session data on servers
   - Store sessions in Redis or database
   - Any server can handle any request

2. Horizontal Scaling
   - Add more instances rather than bigger instances
   - Use load balancers
   - Auto-scaling based on metrics

3. Caching Strategy
   - Application-level caching (Redis, Memcached)
   - CDN for static content
   - Database query caching

4. Database Optimization
   - Read replicas for read-heavy workloads
   - Connection pooling
   - Query optimization
   - Consider NoSQL for specific use cases

5. Asynchronous Processing
   - Queue-based architecture (Azure Service Bus, SQS)
   - Background job processing
   - Decouple components

6. Microservices Architecture
   - Break monolith into services
   - Independent scaling per service
   - Technology choices per service

7. Monitoring and Auto-Scaling
   - Track key metrics (CPU, memory, requests)
   - Set scaling thresholds
   - Predictive scaling where possible

Example stack: Load Balancer → Web Servers (auto-scaling) → App Servers → Redis Cache → Database (with read replicas)
```

---

## Monitoring and Logging

**Q: What monitoring and logging strategy would you implement?**

**Answer:**
```
Monitoring and Logging Strategy:

1. Metrics Collection
   - Infrastructure metrics (CPU, memory, disk, network)
   - Application metrics (request rate, latency, error rate)
   - Business metrics (user signups, revenue)
   - Custom metrics for critical operations

2. Logging Strategy
   - Structured logging (JSON format)
   - Log levels (DEBUG, INFO, WARN, ERROR, FATAL)
   - Centralized log aggregation (ELK stack, Azure Monitor)
   - Log retention policies

3. Alerting
   - Critical alerts: Immediate notification (PagerDuty)
   - Warning alerts: Email/Slack during business hours
   - Avoid alert fatigue with proper thresholds
   - On-call rotation and escalation

4. Dashboards
   - Real-time system health
   - Application performance
   - Business KPIs
   - Team-specific views

5. Distributed Tracing
   - Track requests across services
   - Identify bottlenecks
   - Tools: Jaeger, Zipkin, Azure Application Insights

6. Log Aggregation
   - Collect logs from all sources
   - Search and query capabilities
   - Correlation IDs for request tracing

7. Retention and Compliance
   - Define retention periods per log type
   - Meet compliance requirements
   - Cost-effective storage tiers

Tools: Azure Monitor, CloudWatch, Datadog, New Relic, ELK Stack
```

---

## Security Architecture

**Q: How do you design a secure cloud architecture?**

**Answer:**
```
Security Architecture Principles:

1. Defense in Depth
   - Multiple layers of security
   - Network security + Application security + Data security
   - No single point of failure in security

2. Network Security
   - Private networks (no direct internet exposure)
   - Firewalls and NSGs/Security Groups
   - VPN or Private Link for admin access
   - DDoS protection

3. Identity and Access Management
   - Least privilege principle
   - Multi-factor authentication
   - Just-in-time access for production
   - Regular access reviews

4. Data Protection
   - Encryption at rest (Azure Storage encryption, AWS KMS)
   - Encryption in transit (TLS 1.2+)
   - Key management (Key Vault, KMS)
   - Data classification and handling

5. Application Security
   - Input validation
   - SQL injection prevention
   - XSS protection
   - Secure coding practices
   - Regular security scanning

6. Secrets Management
   - Never in code or config files
   - Key Vault / Secrets Manager
   - Automatic rotation
   - Audit logging

7. Compliance and Auditing
   - Enable all audit logs
   - Regular security assessments
   - Compliance scanning
   - Incident response plan

8. Monitoring and Incident Response
   - Security Information and Event Management (SIEM)
   - Anomaly detection
   - Automated alerts
   - Documented incident response procedures
```

---

## Common System Design Questions

**Q: "Design a URL shortening service like bit.ly"**

**Answer:**
```
System Design for URL Shortener:

1. Requirements
   - Shorten long URLs
   - Redirect short URL to original
   - High availability and scalability
   - Low latency

2. High-Level Design
   - API layer for creating short URLs
   - Redirection service
   - Database for URL mapping
   - Cache for frequently accessed URLs

3. API Endpoints
   - POST /api/shorten - Create short URL
   - GET /{shortCode} - Redirect to original

4. Database Schema
   - short_code (primary key, unique)
   - original_url
   - created_at
   - expires_at (optional)
   - click_count

5. Short Code Generation
   - Base62 encoding of auto-increment ID
   - Or hash of URL with collision handling
   - Length: 6-8 characters for uniqueness

6. Caching Strategy
   - Cache short_code → original_url mapping
   - Redis for sub-millisecond lookups
   - Reduce database load

7. Scalability
   - Stateless API servers
   - Load balancer in front
   - Read replicas for database
   - CDN for static assets

8. Availability
   - Multi-AZ deployment
   - Database failover
   - Health checks

9. Analytics
   - Track clicks per URL
   - Geographic distribution
   - Referrer information

10. Edge Cases
    - URL validation
    - Custom short codes
    - Expiration handling
    - Rate limiting
```

---

**Q: "Design a rate limiter for an API"**

**Answer:**
```
Rate Limiter System Design:

1. Requirements
   - Limit requests per user/IP
   - Different limits per endpoint or user tier
   - Low latency (sub-millisecond)
   - Distributed system support

2. Algorithms

   Token Bucket:
   - Refill tokens at fixed rate
   - Consume token per request
   - Allow burst traffic
   - Simple to implement

   Sliding Window:
   - Track requests in time window
   - More accurate than fixed window
   - Slightly more complex

   Fixed Window:
   - Count requests per time period
   - Reset at period boundary
   - Simple but allows bursts at boundaries

3. Storage Options
   - Redis (recommended): Fast, atomic operations
   - In-memory cache: Single instance only
   - Database: Too slow for rate limiting

4. Implementation (Redis + Lua)
```
KEYS[1] = user_id or IP
ARGV[1] = limit
ARGV[2] = window_size_seconds

Script:
  current = GET key
  if current > limit: reject
  else: INCR key, EXPIRE key
```

5. Distributed Considerations
   - Use Redis cluster for high availability
   - Consistent hashing for key distribution
   - Handle Redis failures gracefully (allow or deny?)

6. Response Headers
   - X-RateLimit-Limit: Maximum requests
   - X-RateLimit-Remaining: Requests left
   - X-RateLimit-Reset: Time until reset
   - HTTP 429 when rate limited

7. Advanced Features
   - Different limits per user tier (free, premium)
   - Whitelist/blacklist
   - Burst allowances
   - Per-endpoint limits

8. Monitoring
   - Track rate limit violations
   - Monitor Redis performance
   - Alert on unusual patterns
```

---

## Architecture Decision Records (ADRs)

**Q: "How do you document architecture decisions?"**

**Answer:**
```
Architecture Decision Records (ADRs):

Purpose:
- Document why decisions were made
- Provide context for future team members
- Avoid repeating discussions

ADR Template:

```
# ADR-001: Use PostgreSQL for Primary Database

## Status
Accepted

## Context
We need a relational database for our application. Requirements include:
- ACID compliance for financial transactions
- Complex queries with joins
- Existing team expertise with SQL

## Decision
We will use PostgreSQL as our primary database.

## Consequences
### Positive
- Strong ACID guarantees
- Rich feature set (JSON, full-text search)
- Excellent tooling and community support

### Negative
- Requires operational expertise
- Not as horizontally scalable as NoSQL
- Steeper learning curve than SQLite

## Alternatives Considered
- MySQL: Less feature-rich JSON support
- MongoDB: No ACID transactions at the time
- SQLite: Not suitable for concurrent access

## Date
2024-01-15

## Authors
John Doe, Jane Smith
```
```

---

## Trade-off Analysis

**Q: "How do you make architecture trade-offs?"**

**Answer:**
```
Trade-off Analysis Framework:

1. Identify Requirements
   - Functional requirements (what system must do)
   - Non-functional requirements (performance, scalability, availability)
   - Constraints (budget, timeline, team skills)

2. List Options
   - Multiple architectural approaches
   - Different technology choices
   - Various implementation strategies

3. Evaluate Each Option
   - Pros and cons
   - Fit with requirements
   - Risk assessment
   - Cost (initial and ongoing)

4. Consider Trade-offs
   - Performance vs Cost
   - Speed vs Quality
   - Flexibility vs Simplicity
   - Consistency vs Availability (CAP theorem)

5. Document Decision
   - Why this option was chosen
   - What was rejected and why
   - Assumptions made
   - Risks and mitigations

6. Review Periodically
   - Revisit decisions as requirements change
   - Technology evolves
   - Team capabilities grow

Example Trade-off:
- Microservices vs Monolith
  - Microservices: Better scalability, harder operations
  - Monolith: Simpler to start, harder to scale later
  - Decision: Start with monolith, extract services as needed
```