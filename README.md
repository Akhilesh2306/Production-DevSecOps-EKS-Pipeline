# Production DevSecOps EKS Pipeline

A production-grade CI/CD and DevSecOps pipeline built with **GitHub Actions**, delivering a 3-tier application (React frontend, Spring Boot backend, PostgreSQL on Amazon RDS) to **Amazon EKS**.

> **Status:** In progress. The pipeline is being built stage by stage; this README is updated as each stage lands.

---

## Pipeline Goals

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/pipeline-overview-dark.svg">
  <img alt="Pipeline: commit on feature/*, Trivy security scan, build and test, SonarQube code quality, build and publish container images, deploy to DEV on EKS, PR to main, deploy to PROD on EKS with manual approval" src="docs/diagrams/pipeline-overview-light.svg">
</picture>

<details>
<summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    C[Commit on<br/>feature/*] --> S[Security scan<br/>Trivy]
    S --> B[Build & test<br/>backend + frontend]
    B --> Q[Code quality<br/>SonarQube]
    Q --> I[Build & publish<br/>container images]
    I --> D[Deploy to DEV<br/>EKS]
    D --> P[PR to main]
    P --> R[Deploy to PROD<br/>EKS, with approval]
```

</details>

| Area | What it covers |
|---|---|
| Source control | Protected `main`, `feature/*` / `bugfix/*` / `hotfix/*` branches, PR-based merges |
| CI | Path-filtered triggers, concurrency control, backend (Maven) and frontend (npm) build & test |
| Security | Repository scanning with Trivy, code quality gates with SonarQube |
| Delivery | Container images, GitHub Environments (`dev`, `prod`), gated production deploys |
| Platform | Amazon EKS, Amazon RDS, Kubernetes manifests per environment |

## Progress

| Stage | Description | Status |
|---|---|---|
| 1 | Project structure and initial workflow | Done |
| 2 | GitHub repository and initial push | Done |
| 3 | Branch protection and environments | Done |
| 4 | Run and verify the initial workflow | Done |
| 5 | Trivy repository security scanning | Done |
| 6 | Backend and frontend build & test | Done |
| 7 | AWS infrastructure: EKS cluster, GitHub OIDC IAM roles, networking | In progress |
| 8+ | Code quality, image publishing, DEV/PROD deployment | Planned |

## CI Workflow

Defined in [`.github/workflows/ci.yaml`](.github/workflows/ci.yaml). It runs on pushes to `feature/**`, `bugfix/**` and `hotfix/**` (only when app code, workflows or `k8s/` change) and on manual dispatch. Newer pushes cancel in-flight runs on the same branch.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/ci-workflow-dark.svg">
  <img alt="CI workflow: the Trivy repository security scan gates two parallel jobs, backend build and test (JDK 21, mvn verify, JaCoCo) and frontend build and test (Node 24, Vite, Vitest coverage)" src="docs/diagrams/ci-workflow-light.svg">
</picture>

<details>
<summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    T[Repository Security Scan<br/>Trivy] --> BE[Backend: Build and Test<br/>JDK 21, mvn verify, JaCoCo]
    T --> FE[Frontend: Build and Test<br/>Node 24, Vite build, Vitest coverage]
```

</details>

| Job | What it does |
|---|---|
| Repository Security Scan | Trivy scans the source tree for vulnerable dependencies, hardcoded secrets, IaC misconfigurations and licenses; any CRITICAL or HIGH finding fails the pipeline |
| Backend: Build and Test | Compiles, unit-tests and packages the Spring Boot API with Maven (cached), producing Surefire and JaCoCo reports |
| Frontend: Build and Test | Installs locked dependencies with `npm ci` (cached), builds with Vite and runs Vitest with coverage |

The build jobs only start after the security scan passes, and they run in parallel.

## Branching and Environments

- `main` is protected by a ruleset: no direct pushes, no force-pushes or deletion, changes land through squash-merged pull requests.
- Work happens on `feature/*`, `bugfix/*` and `hotfix/*` branches.
- GitHub Environments: `dev` accepts deployments only from working branches; `prod` accepts deployments only from `main`.

## Tech Stack

GitHub Actions · Docker · Trivy · SonarQube · Amazon EKS · Amazon RDS (PostgreSQL) · Kubernetes · Java 21 / Spring Boot / Maven · React / Vite / Nginx

## Repository Structure

```text
.
├── .github/workflows/ci.yaml     # CI workflow (grows stage by stage)
├── app/                          # 3-tier user-management application
│   ├── backend/                  # Spring Boot user-management API
│   └── frontend/                 # React (Vite) UI served by Nginx
├── docs/diagrams/                # README diagrams (SVG, light/dark); sources and generator in src/
└── infra/                        # AWS infrastructure (ap-south-1)
    ├── eks/cluster-config.yaml   # eksctl cluster and managed node group
    ├── iam/                      # GitHub OIDC trust policies and least-privilege IAM policies
    └── scripts/setup-network.sh  # DevOps public subnets and private DB subnets in the EKS VPC
```

`k8s/` (DEV/PROD manifests) is added in a later stage. IAM files use an `<AWS_ACCOUNT_ID>` placeholder; substitute your account ID before applying them.

## Security

- No credentials are stored in this repository. The backend reads database settings from environment variables (`DB_URL`, `DB_USER`, `DB_PASSWORD`).
- Secrets are provided through GitHub Secrets and Kubernetes Secrets at deploy time.
- Every change is scanned by Trivy before anything is built.
- GitHub Actions authenticates to AWS through OIDC with short-lived credentials; no long-lived AWS keys. Each IAM role trusts only this repository, scoped to working branches (image push) or to the `dev` / `prod` environment (deploys).
- IAM policies are least-privilege and scoped to the project's ECR repositories and EKS cluster.
- The workflow token defaults to read-only permissions.

