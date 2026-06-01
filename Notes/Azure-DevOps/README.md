# 🔧 Azure DevOps

## What is Azure DevOps?

**In simple words:** Azure DevOps is a set of **developer tools** to plan, build, test, and deploy software. It covers the entire software development lifecycle.

> 💡 **Azure DevOps = Everything you need to go from idea to production.**

---

## Azure DevOps Services

| Service | What It Does | Equivalent |
|---------|-------------|-----------|
| **Azure Boards** | Project management (tasks, sprints) | Jira |
| **Azure Repos** | Source code management (Git) | GitHub |
| **Azure Pipelines** | CI/CD (build and deploy) | Jenkins, GitHub Actions |
| **Azure Test Plans** | Manual and exploratory testing | TestRail |
| **Azure Artifacts** | Package management (npm, NuGet, Maven) | JFrog, Nexus |

---

## Azure Boards

### What is Azure Boards?

A **project tracking tool** using work items, sprints, and Kanban boards.

### Work Item Types

| Type | Purpose |
|------|---------|
| **Epic** | Large body of work (e.g., "User Management System") |
| **Feature** | A feature within an epic (e.g., "User Registration") |
| **User Story** | A specific requirement (e.g., "User can reset password") |
| **Task** | A to-do item within a story |
| **Bug** | A defect to fix |

### Process Templates

| Template | Best For |
|----------|---------|
| **Agile** | Agile teams (User Stories) |
| **Scrum** | Scrum teams (Product Backlog Items) |
| **CMMI** | Formal change management |
| **Basic** | Simple task tracking |

---

## Azure Repos

### What is Azure Repos?

**Git repositories** hosted in Azure DevOps.

### Key Features

- **Unlimited private Git repos** (free for up to 5 users)
- **Branch policies** – require pull requests, reviewers, build validation
- **Pull requests** with code reviews and comments
- **Branch protection** – prevent direct pushes to main

### Branch Strategy

```
main (production)
├── develop (integration branch)
│   ├── feature/user-login
│   ├── feature/dashboard
│   └── bugfix/fix-crash
└── release/v1.0
```

---

## Azure Pipelines

### What is Azure Pipelines?

A **CI/CD service** that automatically builds, tests, and deploys your code.

> 💡 **Pipeline = An assembly line.** Code goes in → tests run → app gets deployed.

### CI vs CD

| Concept | What It Does |
|---------|-------------|
| **CI (Continuous Integration)** | Automatically build and test code when changes are pushed |
| **CD (Continuous Delivery)** | Automatically deploy to staging (manual approval for prod) |
| **CD (Continuous Deployment)** | Automatically deploy all the way to production |

### Pipeline Types

| Type | Format | Use Case |
|------|--------|----------|
| **YAML Pipeline** | Code (azure-pipelines.yml) | Recommended, version-controlled |
| **Classic Pipeline** | GUI-based | Legacy, quick setup |

### YAML Pipeline Example

```yaml
# azure-pipelines.yml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: '18.x'
          - script: |
              npm install
              npm run build
              npm test
            displayName: 'Build and Test'
          - task: PublishBuildArtifacts@1
            inputs:
              pathToPublish: '$(Build.ArtifactStagingDirectory)'

  - stage: Deploy
    dependsOn: Build
    jobs:
      - deployment: DeployProd
        environment: 'production'
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureWebApp@1
                  inputs:
                    appName: 'my-web-app'
                    package: '$(Pipeline.Workspace)/**/*.zip'
```

### Key Pipeline Concepts

| Concept | Meaning |
|---------|---------|
| **Trigger** | What starts the pipeline (push, PR, schedule) |
| **Pool/Agent** | The machine that runs the pipeline |
| **Stage** | A major phase (Build, Test, Deploy) |
| **Job** | A set of steps that run on one agent |
| **Step** | A single action (run script, run task) |
| **Task** | A pre-built action (e.g., AzureWebApp@1) |
| **Artifact** | Build output passed between stages |
| **Environment** | Target deployment environment (dev, staging, prod) |
| **Approval** | Manual gate before deployment |

### Self-Hosted vs Microsoft-Hosted Agents

| Feature | Microsoft-Hosted | Self-Hosted |
|---------|-----------------|-------------|
| Setup | None (ready to use) | You install and maintain |
| Cost | Free (limited minutes) | Your infrastructure |
| Customization | Limited | Full control |
| Scaling | Automatic | Manual |
| Use case | Most projects | Special software needs, private network |

---

## Azure Artifacts

### What is Azure Artifacts?

A **package management** service for hosting npm, NuGet, Maven, Python, and Universal packages.

- Create **private feeds** for your packages
- **Upstream sources** – cache public packages (npm, NuGet)
- **Versioning** and **retention policies**

---

## Azure Test Plans

- **Manual testing** with test cases and test suites
- **Exploratory testing** with browser extension
- **Test tracking** and reporting

---

## Service Connections

Used to connect Azure Pipelines to external services:

| Connection | Purpose |
|-----------|---------|
| **Azure Resource Manager** | Deploy to Azure subscriptions |
| **Docker Registry** | Push/pull container images |
| **Kubernetes** | Deploy to AKS clusters |
| **SSH** | Connect to remote servers |
| **GitHub** | Source code from GitHub repos |

---

## Variable Groups and Secrets

```yaml
# Using variables in pipeline
variables:
  - group: 'my-variable-group'     # From library
  - name: buildConfiguration
    value: 'Release'

# Reference in steps
steps:
  - script: echo $(buildConfiguration)
```

- Store secrets in **Variable Groups** (marked as secret)
- Better: Link to **Azure Key Vault** for secrets
- Never hardcode secrets in YAML files!

---

## Environments and Approvals

```yaml
# Deployment with environment approval
- stage: DeployProd
  jobs:
    - deployment: DeployProduction
      environment: 'production'    # Requires manual approval
      strategy:
        runOnce:
          deploy:
            steps:
              - script: echo "Deploying to production"
```

Configure **approvals and gates** on environments:
- **Pre-deployment approvals** – someone must approve
- **Gates** – check external conditions (e.g., no active incidents)
- **Business hours** – only deploy during working hours

---

## Azure DevOps vs GitHub Actions

| Feature | Azure DevOps | GitHub Actions |
|---------|-------------|---------------|
| Source control | Azure Repos | GitHub |
| CI/CD | Azure Pipelines | GitHub Actions |
| Project management | Azure Boards | GitHub Projects |
| Package management | Azure Artifacts | GitHub Packages |
| Best for | Enterprise, Microsoft stack | Open source, GitHub-centric |

---

## Best Practices

1. ✅ Use **YAML pipelines** (not Classic) – version-controlled, reviewable
2. ✅ Enable **branch policies** – require PRs, reviewers, build validation
3. ✅ Use **environments with approvals** for production deployments
4. ✅ Store secrets in **Key Vault**, not in pipeline variables
5. ✅ Use **templates** to reuse pipeline logic across projects
6. ✅ Run **automated tests** in every pipeline
7. ✅ Use **artifact feeds** to cache dependencies (faster builds)
8. ✅ Follow **GitFlow** or **trunk-based development** branching strategy

---

## Summary

| Concept | One-Line Summary |
|---------|-----------------|
| Azure Boards | Project and task management |
| Azure Repos | Git source control |
| Azure Pipelines | CI/CD build and deploy |
| Azure Artifacts | Package hosting (npm, NuGet, etc.) |
| Azure Test Plans | Manual and automated testing |
| YAML Pipeline | Code-defined build and deploy process |
| Environments | Deployment targets with approvals |
