# CI/CD, Azure DevOps & Deployment
## AKSiQ Interview Prep — JD: "Azure DevOps, CI/CD Pipelines, Release Versioning, Rollback"

---

## Q1: What is CI/CD?

| Term | What | Analogy |
|------|------|---------|
| **CI (Continuous Integration)** | Every code push → auto build + auto test | Every time you save a document, spell-check runs automatically |
| **CD (Continuous Delivery)** | Code is always READY to deploy (manual approval) | Document is always ready to send, but you click "Send" |
| **CD (Continuous Deployment)** | Code auto-deploys to production (no manual step) | Document auto-sends when spell-check passes |

```
Developer pushes code
    ↓
CI Pipeline runs:
    [Restore packages] → [Build] → [Run unit tests] → [Run integration tests] → [Code analysis]
    ↓
CD Pipeline runs:
    [Build Docker image] → [Push to registry] → [Deploy to Dev] → [Deploy to QA] → [Manual approval] → [Deploy to Production]
```

---

## Q2: Azure DevOps — Components

| Component | What It Does |
|-----------|-------------|
| **Azure Boards** | Work tracking (like Jira — user stories, tasks, sprints) |
| **Azure Repos** | Git repository hosting |
| **Azure Pipelines** | CI/CD pipelines (build, test, deploy) |
| **Azure Test Plans** | Manual and automated test management |
| **Azure Artifacts** | Package management (NuGet, npm feeds) |

---

## Q3: YAML Pipeline Example (Azure DevOps)

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include:
      - main
      - develop

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'
  dotnetVersion: '8.0.x'

stages:
  # ---- BUILD & TEST ----
  - stage: Build
    jobs:
      - job: BuildAndTest
        steps:
          - task: UseDotNet@2
            inputs:
              packageType: 'sdk'
              version: $(dotnetVersion)

          - script: dotnet restore
            displayName: 'Restore packages'

          - script: dotnet build --configuration $(buildConfiguration) --no-restore
            displayName: 'Build project'

          - script: dotnet test --configuration $(buildConfiguration) --no-build --collect:"XPlat Code Coverage"
            displayName: 'Run tests'

          - script: dotnet publish -c $(buildConfiguration) -o $(Build.ArtifactStagingDirectory)
            displayName: 'Publish'

          - task: PublishBuildArtifacts@1
            inputs:
              pathToPublish: $(Build.ArtifactStagingDirectory)
              artifactName: 'drop'

  # ---- DEPLOY TO DEV ----
  - stage: DeployDev
    dependsOn: Build
    condition: succeeded()
    jobs:
      - deployment: DeployToDev
        environment: 'Development'
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Deploying to Development..."

  # ---- DEPLOY TO PRODUCTION (with approval) ----
  - stage: DeployProd
    dependsOn: DeployDev
    condition: succeeded()
    jobs:
      - deployment: DeployToProd
        environment: 'Production'  # Has manual approval gate
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Deploying to Production..."
```

---

## Q4: GitHub Actions Pipeline Example

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Restore
        run: dotnet restore

      - name: Build
        run: dotnet build --no-restore -c Release

      - name: Test
        run: dotnet test --no-build -c Release --collect:"XPlat Code Coverage"

      - name: Publish
        run: dotnet publish -c Release -o ./publish

      - name: Build Docker image
        run: docker build -t myapp:${{ github.sha }} .

      - name: Push to Azure Container Registry
        run: |
          docker tag myapp:${{ github.sha }} myregistry.azurecr.io/myapp:${{ github.sha }}
          docker push myregistry.azurecr.io/myapp:${{ github.sha }}
```

---

## Q5: Deployment Environments

```
DEV → QA → UAT → PRODUCTION

DEV:  Developers test their code. Auto-deploy on every push.
QA:   QA team tests. Deploy after build passes.
UAT:  Business/client tests. Deploy after QA sign-off.
PROD: Live users. Deploy after UAT approval + manual gate.
```

---

## Q6: Deployment Strategies

| Strategy | How It Works | Risk | Rollback |
|----------|-------------|------|----------|
| **Rolling** | Replace instances one by one | Low | Redeploy old version |
| **Blue-Green** | Two identical environments. Switch traffic from Blue (old) to Green (new) | Very low | Switch back to Blue |
| **Canary** | Send 5% traffic to new version, monitor, then gradually increase | Lowest | Route all traffic back to old |
| **Big Bang** | Replace everything at once | Highest | Redeploy old version |

### Blue-Green Deployment

```
BEFORE:
  [Load Balancer] → [Blue v1.0] ← All traffic goes here
                    [Green v1.1] ← New version deployed, not receiving traffic

SWITCH:
  [Load Balancer] → [Green v1.1] ← Traffic switched to new version
                    [Blue v1.0] ← Kept as backup

ROLLBACK (if issues):
  [Load Balancer] → [Blue v1.0] ← Instantly switch back
```

---

## Q7: Release Versioning

### Semantic Versioning (SemVer)

```
MAJOR.MINOR.PATCH  →  2.4.1

MAJOR: Breaking changes (2.0.0 → APIs changed, old clients break)
MINOR: New features, backward compatible (2.4.0 → added new endpoint)
PATCH: Bug fixes, backward compatible (2.4.1 → fixed a calculation error)
```

### Git Tagging for Releases

```bash
# Tag a release
git tag -a v2.4.1 -m "Fix order calculation bug"
git push origin v2.4.1

# Pipeline triggers on tag
trigger:
  tags:
    include:
      - 'v*'
```

---

## Q8: Rollback Strategies

```
Scenario: Production deployment breaks something

Option 1: REDEPLOY previous version
  → Build pipeline for the previous commit/tag → deploy it
  → Slow but safe

Option 2: BLUE-GREEN switch back
  → Just route traffic back to the old environment
  → Instant, best option if you have blue-green setup

Option 3: FEATURE FLAGS
  → Toggle the new feature OFF without redeploying
  → Fastest, requires feature flag system (LaunchDarkly, Azure App Configuration)

Option 4: DATABASE ROLLBACK
  → If migration was involved, run the Down() migration
  → Dangerous — only if you have tested rollback scripts
```

**Your answer:** "I prefer blue-green deployments for critical services. We always have the previous version running, so rollback is just switching the load balancer. For smaller changes, we use feature flags to toggle features without redeployment."

---

## Q9: Docker in CI/CD

```dockerfile
# Multi-stage Dockerfile (production-optimized)
# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app

# Stage 2: Run (smaller image, no SDK)
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

```yaml
# docker-compose.yml (local development)
version: '3.8'
services:
  api:
    build: .
    ports:
      - "5000:8080"
    environment:
      - ConnectionStrings__Default=Server=db;Database=AppDb;User=sa;Password=YourPass123!
    depends_on:
      - db
      - redis

  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourPass123!
    ports:
      - "1433:1433"

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
```

---

## Q10: Static Code Analysis & Quality Gates

| Tool | What It Does |
|------|-------------|
| **SonarQube** | Code quality, bugs, vulnerabilities, code smells, coverage |
| **StyleCop** | C# coding style enforcement |
| **dotnet format** | Auto-format code |
| **Roslyn Analyzers** | Compile-time code analysis in .NET |

```yaml
# Quality gate in pipeline — fail build if quality drops
- script: |
    dotnet sonarscanner begin /k:"my-project" /d:sonar.host.url="https://sonar.aksiq.com"
    dotnet build
    dotnet test --collect:"XPlat Code Coverage"
    dotnet sonarscanner end
  displayName: 'SonarQube Analysis'
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| CI | Auto build + test on every push |
| CD | Auto deploy (or ready to deploy with approval) |
| Azure DevOps | Boards + Repos + Pipelines + Test Plans + Artifacts |
| Environments | Dev → QA → UAT → Prod (with approval gates) |
| Blue-Green | Two environments, switch traffic, instant rollback |
| Canary | Gradual rollout (5% → 25% → 100%), lowest risk |
| SemVer | MAJOR.MINOR.PATCH (breaking.feature.bugfix) |
| Docker multi-stage | Build in SDK image, run in smaller ASP.NET image |
| docker-compose | Local dev with all dependencies (DB, Redis, etc.) |
