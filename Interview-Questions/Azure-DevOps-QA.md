# 🔧 Azure DevOps Interview Q&A

### Q1: What is CI/CD?
**A:**
- **CI (Continuous Integration):** Automatically build and test code every time a developer pushes changes
- **CD (Continuous Delivery):** Automatically deploy to staging. Production needs manual approval
- **CD (Continuous Deployment):** Automatically deploy all the way to production (no manual step)

---

### Q2: What are the components of Azure DevOps?
**A:**
- **Azure Boards:** Project management (work items, sprints, Kanban)
- **Azure Repos:** Git repositories
- **Azure Pipelines:** CI/CD (build and deploy)
- **Azure Test Plans:** Testing management
- **Azure Artifacts:** Package feeds (npm, NuGet, Maven)

---

### Q3: Explain YAML vs Classic pipelines.
**A:**
| Feature | YAML | Classic |
|---------|------|---------|
| Definition | Code file (azure-pipelines.yml) | GUI/visual editor |
| Version control | ✅ In Git with code | ❌ Stored in Azure DevOps |
| Review via PR | ✅ | ❌ |
| Templates | ✅ Easy reuse | ❌ Limited |
| Recommendation | ✅ Use this | Legacy |

---

### Q4: What is the difference between a Stage, Job, and Step in Azure Pipelines?
**A:**
- **Stage:** A major phase (Build, Test, Deploy). Can have approvals
- **Job:** A collection of steps that run on one agent. Jobs in a stage can run in parallel
- **Step:** A single task or script (e.g., npm install, run tests, deploy)

```
Stage: Build
  └── Job: BuildApp
        ├── Step: Install dependencies
        ├── Step: Build code
        └── Step: Run tests
Stage: Deploy
  └── Job: DeployProd
        ├── Step: Download artifact
        └── Step: Deploy to App Service
```

---

### Q5: How do you handle secrets in Azure Pipelines?
**A:**
1. Use **Variable Groups** marked as secret
2. **Better:** Link Variable Groups to **Azure Key Vault**
3. Never hardcode secrets in YAML
4. Use **Service Connections** with service principal or managed identity
5. Secrets are masked in pipeline logs

---

### Q6: What are Branch Policies in Azure Repos?
**A:** Rules applied to branches:
- **Require pull requests** (no direct push to main)
- **Minimum number of reviewers** (e.g., 2 approvals)
- **Build validation** (pipeline must pass before merge)
- **Comment resolution** (all comments must be resolved)
- **Linked work items** (PR must reference a work item)

---

### Q7: What is a Service Connection?
**A:** A **secure link** between Azure Pipelines and external services:
- **Azure Resource Manager:** Deploy to Azure
- **Docker Registry:** Push/pull images (ACR, Docker Hub)
- **Kubernetes:** Deploy to AKS
- **GitHub:** Access code repos
- Uses **service principal** or **managed identity** for authentication

---

### Q8: How do you implement a multi-stage deployment pipeline?
**A:**
```yaml
stages:
  - stage: Build
    jobs:
      - job: BuildAndTest
        steps: [build, test, publish artifact]
  
  - stage: DeployDev
    dependsOn: Build
    jobs:
      - deployment: DeployToDev
        environment: 'dev'
  
  - stage: DeployProd
    dependsOn: DeployDev
    jobs:
      - deployment: DeployToProd
        environment: 'production'  # Manual approval configured here
```

---

### Q9: What deployment strategies do you know?
**A:**
| Strategy | How It Works | Risk |
|----------|-------------|------|
| **Rolling** | Update instances in batches | Medium |
| **Blue-Green** | Two environments, swap traffic | Low |
| **Canary** | Route small % of traffic to new version | Low |
| **Recreate** | Stop old, deploy new | High (downtime) |
| **A/B Testing** | Route specific users to new version | Low |

---

### Q10: What are Pipeline Templates and why use them?
**A:** Templates are **reusable YAML files** that define steps, jobs, or stages. Benefits:
- **DRY (Don't Repeat Yourself)** – write once, use in many pipelines
- **Standardization** – enforce best practices across teams
- **Maintenance** – update in one place, applies everywhere

```yaml
# template: build-template.yml
parameters:
  - name: projectPath
    type: string
steps:
  - script: dotnet build ${{ parameters.projectPath }}
  - script: dotnet test ${{ parameters.projectPath }}

# Usage in pipeline:
steps:
  - template: build-template.yml
    parameters:
      projectPath: './src/MyApp'
```

---

### Q11: How do you handle database deployments in CI/CD?
**A:**
1. Use **migrations** (Entity Framework, Flyway, Liquibase)
2. Run migrations as a **pipeline step** before app deployment
3. Always test migrations on a **staging database** first
4. Keep migrations **backward compatible** (old and new code should work)
5. Use **dacpac** for SQL Server deployments

---

### Q12: What is GitFlow vs Trunk-Based Development?
**A:**
| Feature | GitFlow | Trunk-Based |
|---------|---------|-------------|
| Branches | main, develop, feature, release, hotfix | main + short-lived feature branches |
| Complexity | High | Low |
| Merge frequency | Less frequent | Very frequent (daily) |
| Best for | Versioned releases | CI/CD, fast delivery |

---

### Q13: How do you monitor pipeline performance?
**A:**
- Track **pipeline duration** trends
- Monitor **test pass rates**
- Track **deployment frequency** and **lead time**
- Alert on **pipeline failures**
- Use **DORA metrics:** Deployment Frequency, Lead Time, Change Failure Rate, MTTR

---

### Q14: What is Infrastructure as Code and how do you integrate it with Azure DevOps?
**A:**
- **IaC** = Define infrastructure in code (Terraform, Bicep, ARM)
- Store IaC in **Azure Repos** (version controlled)
- Run `terraform plan` in **Build stage**
- Run `terraform apply` in **Deploy stage** with approval
- Use **remote state** (Azure Storage) shared across pipelines

---

### Q15: How do you implement rollback in Azure Pipelines?
**A:**
1. **App Service:** Swap deployment slots back (instant rollback)
2. **Kubernetes:** `kubectl rollout undo deployment/myapp`
3. **Terraform:** Apply previous state or version
4. **Database:** Run reverse migration
5. Keep **previous build artifacts** for quick redeployment
6. Use **feature flags** to disable features without redeploying
