# CI/CD Interview Mastery

## Core Concepts

**Q1: What is the difference between CI and CD?**

**Answer:**
```
CI (Continuous Integration):
- Developers merge code frequently into shared repository
- Automated builds and tests run on every change
- Goal: Detect integration issues early
- Example: Every push triggers build and unit tests

CD has two meanings:

Continuous Delivery:
- Code is always in a deployable state
- Automated deployment to staging
- Manual approval for production
- Goal: Make releases low-risk and predictable

Continuous Deployment:
- Every change that passes tests is deployed to production
- No manual intervention
- Requires comprehensive automated tests
- Goal: Fast feedback from production

Most teams start with CI, add Continuous Delivery, then Continuous Deployment.
```

---

## Deployment Strategies

**Q2: Explain Blue-Green Deployment.**

**Answer:**
```
Blue-Green Deployment uses two identical production environments.

Setup:
- Blue: Current production environment
- Green: Idle environment with new version

Process:
1. Deploy new version to Green
2. Run tests on Green
3. Switch load balancer/traffic to Green
4. Blue becomes idle (can be kept as rollback option)
5. Next deployment: deploy to Blue, switch back

Benefits:
- Zero downtime
- Instant rollback capability
- Test in production-like environment before switch

Implementation in Azure:
- Two App Service slots (production + staging)
- Swap slots after validation
- Or use Azure Traffic Manager with weighted routing

Implementation in AWS:
- Two Auto Scaling Groups
- Update load balancer target group
- Or use Route 53 with weighted routing
```

---

**Q3: Explain Canary Deployment.**

**Answer:**
```
Canary Deployment gradually shifts traffic to new version.

Process:
1. Deploy new version alongside old
2. Route small percentage of traffic (5-10%) to new version
3. Monitor metrics (errors, latency, user feedback)
4. If healthy, gradually increase traffic (25% → 50% → 100%)
5. If issues, quickly route all traffic back to old version

Benefits:
- Risk reduced by limiting blast radius
- Real user feedback before full rollout
- Easy rollback

Metrics to monitor:
- Error rate
- Response time
- Resource usage
- Business metrics (conversion rate, etc.)

Implementation:
- Azure: Application Gateway with weighted backend pools
- AWS: ALB with weighted target groups
- Kubernetes: Argo Rollouts or Flagger
- Feature flags with gradual rollout
```

---

**Q4: Explain Rolling Deployment.**

**Answer:**
```
Rolling Deployment updates instances gradually, one at a time or in small batches.

Process:
1. Start with N instances running version 1.0
2. Take down 1 instance, update to version 2.0
3. Verify health
4. Repeat until all instances updated

Benefits:
- No extra infrastructure needed
- Gradual update
- Resource efficient

Drawbacks:
- Mixed versions during deployment
- Slower than Blue-Green
- Rollback requires redeploying old version

Configuration:
- Batch size: How many instances to update at once
- Pause time: Wait between batches
- Failure threshold: When to stop and rollback

I use Rolling Deployment for non-critical applications where brief mixed-version state is acceptable.
```

---

## Rollback Strategies

**Q5: How do you handle failed deployments?**

**Answer:**
```
Rollback strategies:

1. Automated Rollback
   - Monitor health checks after deployment
   - If health check fails, automatically rollback
   - Example: If error rate > 5%, trigger rollback

2. Manual Rollback (Blue-Green)
   - Keep previous environment ready
   - Switch traffic back to old version
   - Fast recovery (seconds)

3. Code Rollback
   - Revert to previous git commit
   - Redeploy previous version
   - Slower but works for all deployment types

4. Database Considerations
   - Database changes are harder to rollback
   - Use backwards-compatible schema changes
   - Separate schema migrations from application deployments
   - Have rollback scripts ready

Rollback checklist:
- [ ] Backup before deployment
- [ ] Test rollback procedure in staging
- [ ] Document rollback steps
- [ ] Monitor after rollback
```

---

## Secrets Management in CI/CD

**Q6: How do you handle secrets in CI/CD pipelines?**

**Answer:**
```
I never store secrets in code or configuration files.

Approach:

1. Pipeline Secrets Storage:
   - GitHub Actions: Repository secrets
   - Azure DevOps: Variable groups with secret variables
   - Jenkins: Credentials plugin

2. Runtime Secrets:
   - Azure Key Vault
   - AWS Secrets Manager
   - HashiCorp Vault
   - Kubernetes secrets

3. Access Pattern:
   - Retrieve at runtime, not build time when possible
   - Use short-lived credentials
   - Rotate regularly

4. Example in GitHub Actions:
```
jobs:
  deploy:
    steps:
      - name: Deploy
        env:
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
        run: ./deploy.sh
```

5. Best Practices:
   - Different secrets per environment
   - Audit access logs
   - Never log secret values
   - Use masked output in CI logs

Common mistake: Hardcoding secrets in pipeline YAML files.
```

---

## GitHub Actions for CI/CD

**Q7: Create a complete CI/CD pipeline for a Node.js application.**

**Answer:**
```
.github/workflows/deploy.yml:
```
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  AZURE_WEBAPP_NAME: myapp
  AZURE_WEBAPP_PACKAGE_PATH: '.'

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build

  cd-dev:
    needs: ci
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Deploy to Dev
        uses: azure/webapps-deploy@v2
        with:
          app-name: ${{ env.AZURE_WEBAPP_NAME }}-dev
          publish-profile: ${{ secrets.AZUREAPPSERVICE_PUBLISHPROFILE_DEV }}
          package: ${{ env.AZURE_WEBAPP_PACKAGE_PATH }}

  cd-prod:
    needs: ci
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://myapp.azurewebsites.net
    steps:
      - uses: actions/checkout@v3

      - name: Deploy to Production
        uses: azure/webapps-deploy@v2
        with:
          app-name: ${{ env.AZURE_WEBAPP_NAME }}
          publish-profile: ${{ secrets.AZUREAPPSERVICE_PUBLISHPROFILE_PROD }}
          package: ${{ env.AZURE_WEBAPP_PACKAGE_PATH }}
```
```

---

## Jenkins Pipeline Example

**Q8: Create a Jenkins declarative pipeline.**

**Answer:**
```
Jenkinsfile:
```
pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = 'myregistry.azurecr.io'
        IMAGE_NAME = 'myapp'
    }

    stages {
        stage('Build') {
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
            post {
                always {
                    junit 'test-results/*.xml'
                }
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    docker.build("${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Deploy to Staging') {
            when {
                branch 'develop'
            }
            steps {
                sh 'kubectl apply -f k8s/staging/'
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                input message: 'Deploy to production?'
                sh 'kubectl apply -f k8s/production/'
            }
        }
    }

    post {
        success {
            slackSend channel: '#deployments',
                      message: "Build ${BUILD_NUMBER} succeeded"
        }
        failure {
            slackSend channel: '#deployments',
                      message: "Build ${BUILD_NUMBER} failed"
        }
    }
}
```
```

---

## Azure DevOps Pipelines

**Q9: Create an Azure DevOps pipeline YAML.**

**Answer:**
```
azure-pipelines.yml:
```
trigger:
  branches:
    include:
      - main
      - develop

variables:
  vmImageName: 'ubuntu-latest'
  azureServiceConnection: 'AzureServiceConnection'
  webAppName: 'mywebapp'

stages:
- stage: Build
  displayName: 'Build and Test'
  jobs:
  - job: Build
    pool:
      vmImage: $(vmImageName)
    steps:
    - task: NodeTool@0
      inputs:
        versionSpec: '18.x'

    - script: |
        npm install
        npm run build
        npm test
      displayName: 'Build and Test'

    - task: PublishTestResults@2
      inputs:
        testResultsFormat: 'JUnit'
        testResultsFiles: '**/test-results.xml'

- stage: DeployDev
  displayName: 'Deploy to Development'
  dependsOn: Build
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
  jobs:
  - deployment: Deploy
    environment: 'development'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            inputs:
              azureSubscription: $(azureServiceConnection)
              appName: '$(webAppName)-dev'
              package: '$(System.DefaultWorkingDirectory)/**/*.zip'

- stage: DeployProd
  displayName: 'Deploy to Production'
  dependsOn: Build
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: Deploy
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            inputs:
              azureSubscription: $(azureServiceConnection)
              appName: $(webAppName)
              package: '$(System.DefaultWorkingDirectory)/**/*.zip'
```
```

---

## Common CI/CD Interview Questions

**Q: "How do you ensure zero-downtime deployments?"**

**Answer:**
```
Strategies for zero downtime:

1. Blue-Green Deployment
   - Two identical environments
   - Switch traffic after validation
   - Instant rollback capability

2. Rolling Updates
   - Update instances gradually
   - Health checks before proceeding
   - Keep minimum healthy instances

3. Canary Releases
   - Gradual traffic shift
   - Monitor metrics at each stage
   - Quick rollback if issues detected

4. Feature Flags
   - Deploy code with features disabled
   - Enable features gradually
   - Easy to disable if problems

5. Database Considerations
   - Backwards-compatible schema changes
   - Separate migrations from deployments
   - Use expand-contract pattern

6. Load Balancer Configuration
   - Connection draining
   - Health checks
   - Session affinity if needed

7. Monitoring
   - Real-time error rate monitoring
   - Automated rollback triggers
   - Clear rollback procedures

Implementation depends on infrastructure and application requirements.
```

---

**Q: "How do you handle database migrations in CI/CD?"**

**Answer:**
```
Database migration strategies:

1. Separate Migration Pipeline
   - Run migrations before application deployment
   - Verify migration success
   - Then deploy application

2. Backwards-Compatible Changes
   - Add columns as nullable first
   - Don't drop columns immediately
   - Use expand-contract pattern

3. Versioned Migrations
   - Number migrations sequentially
   - Idempotent scripts where possible
   - Track applied migrations

4. Rollback Strategy
   - Write down migration scripts
   - Test rollbacks in staging
   - Keep migration window small

5. Tools
   - Flyway for Java applications
   - Alembic for Python
   - Entity Framework Migrations for .NET
   - Knex.js for Node.js

6. Best Practices
   - Never modify applied migrations
   - Test on production-like data
   - Monitor migration performance
   - Have DBA on standby for production

Example approach:
- Stage 1: Add new column (nullable)
- Deploy application v1 (supports both schemas)
- Stage 2: Backfill data, make column NOT NULL
- Deploy application v2 (uses new column)
- Stage 3: Remove old column (if needed)
```

---

## CI/CD Best Practices

```
DO:
- Automate everything possible
- Run tests on every commit
- Use feature branches
- Deploy to staging first
- Monitor after deployment
- Have rollback procedures
- Use infrastructure as code
- Version your pipelines
- Document deployment process
- Practice disaster recovery

DON'T:
- Deploy directly to production from local
- Skip testing stages
- Ignore failed builds
- Deploy without monitoring
- Make manual changes in production
- Store secrets in code
- Deploy during peak hours (unless necessary)
- Skip database backups before migrations

Pipeline stages example:
1. Build (compile, package)
2. Unit Tests
3. Security Scans
4. Integration Tests
5. Deploy to Dev
6. Smoke Tests
7. Deploy to Staging
8. UAT / Manual Testing
9. Deploy to Production
10. Post-deployment verification
```