# Production DevSecOps EKS Pipeline

A production-grade CI/CD and DevSecOps pipeline built with **GitHub Actions**, delivering a 3-tier application (React frontend, Spring Boot backend, PostgreSQL on Amazon RDS) to **Amazon EKS**.

> **Status:** In progress. The pipeline is being built stage by stage; this README is updated as each stage lands.

---

## Pipeline Goals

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
| 3 | Branch protection and environments | Planned |
| 4 | Run and verify the initial workflow | Planned |
| 5 | Trivy repository security scanning | Planned |
| 6 | Backend and frontend build & test | Planned |
| 7+ | AWS infrastructure, image publishing, DEV/PROD deployment | Planned |

## Tech Stack

GitHub Actions · Docker · Trivy · SonarQube · Amazon EKS · Amazon RDS (PostgreSQL) · Kubernetes · Java 21 / Spring Boot / Maven · React / Vite / Nginx

## Repository Structure

```text
.
├── .github/workflows/ci.yaml     # CI workflow (grows stage by stage)
└── app/                          # 3-tier user-management application
    ├── backend/                  # Spring Boot user-management API
    └── frontend/                 # React (Vite) UI served by Nginx
```

`infrastructure/` (EKS config, networking) and `kubernetes/` (DEV/PROD manifests) are added in later stages.

## Security

- No credentials are stored in this repository. The backend reads database settings from environment variables (`DB_URL`, `DB_USER`, `DB_PASSWORD`).
- Secrets are provided through GitHub Secrets and Kubernetes Secrets at deploy time.

