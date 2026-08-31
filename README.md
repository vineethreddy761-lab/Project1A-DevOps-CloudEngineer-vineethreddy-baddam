# NovaPay: Enterprise CI/CD & Zero-Downtime Pipeline

## 🚀 Project Overview
NovaPay is a mock enterprise banking application. This repository contains the complete infrastructure and CI/CD architecture required to safely build, test, and deploy code in a highly regulated financial environment. 

The pipeline enforces strict security and compliance gates while enabling zero-downtime deployments via Kubernetes and GitOps.

## 🏗️ Architecture & Deliverables
This project is structured across 5 core engineering domains:

1. **[Pipeline Architecture](docs/01-pipeline-architecture/)**
   * 8-Stage CI/CD GitHub Actions workflow.
   * Parallel security scanning (Trivy, SonarQube, ZAP).
2. **[Deployment Strategies](docs/02-deployment-strategies/)**
   * Zero-downtime Blue-Green rollout architecture via Istio.
   * Statistical Canary promotion model.
3. **[Compliance & Policy-as-Code](docs/03-compliance-gates/)**
   * RBI & PCI-DSS v4.0 regulatory mapping.
   * Open Policy Agent (OPA) Rego policies for Kubernetes admission control.
4. **[Database Migrations](docs/04-database-migration/)**
   * Expand-Contract pattern for zero-downtime PostgreSQL schema updates.
5. **[Environment Promotion](docs/05-environment-promotion/)**
   * Automated GitOps lifecycle (Dev -> Staging -> Prod) driven by ArgoCD and CAB approval gates.

## 🛠️ Tech Stack
* **CI/CD:** GitHub Actions, ArgoCD
* **Containers & Orchestration:** Docker, Kubernetes (EKS), Istio
* **Security & Compliance:** SonarQube, Trivy, OWASP ZAP, OPA/Kyverno, Cosign
* **Database:** PostgreSQL (pgroll)

## 👤 Author
**Vineeth Reddy Baddam**
Cloud & DevOps Engineer | [LinkedIn Profile] | [Portfolio]
