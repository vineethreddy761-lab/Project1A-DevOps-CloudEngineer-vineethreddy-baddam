# NovaPay Digital Bank: Zero-Downtime CI/CD Architecture

## 1. Executive Summary
This document outlines the 8-stage production-grade CI/CD pipeline for NovaPay Digital Bank. The architecture transitions the bank from high-risk, bi-weekly manual SSH deployments to automated, secure, multiple-times-a-day deployments with a sub-2-hour commit-to-production lifecycle.

## 2. Branching Strategy
We enforce **Trunk-Based Development** to prioritize velocity and integration:
* **Feature Branches:** Short-lived branches merged into `main` within 24 hours.
* **Branch Protection:** Direct pushes to `main` are blocked. All merges require at least one peer review.
* **Security:** GPG/SSH signed commits are mandatory for a secure chain of trust.

## 3. The 8 Canonical Pipeline Stages

### Stage 1: Source Control & Trigger
* **Tools:** GitHub, GitHub Actions
* **Triggers:** Push/Pull Request events to the `main` branch.
* **Gate:** Code review approval and verified signed commits. 

### Stage 2: Build & Compilation
* **Tools:** Gradle (Java/Spring Boot), Docker
* **Process:** Multi-stage Docker builds utilizing layer caching.
* **Artifact Versioning:** Semantic Versioning (SemVer) with Git SHA and build timestamp applied.
* **Gate:** 100% unit tests pass with minimum 80% line coverage and 70% branch coverage.

### Stage 3: Static Analysis (SAST)
* **Tools:** SonarQube
* **Process:** Source code scanned for security flaws, PII handling issues, and technical debt.
* **Quality Gate:** Pipeline is blocked if there are >0 Critical vulnerabilities, >2 High vulnerabilities, or new code technical debt ratio exceeds 5%.

### Stage 4: Dependency & Container Scanning
* **Tools:** Trivy, FOSSA/Scancode
* **Process:** Scans the built container image and generates an SBOM (Software Bill of Materials) in CycloneDX/SPDX format.
* **Quality Gate:** Pipeline blocked on Critical CVEs (or High if CVSS > 8.0). FOSSA verifies license compliance (GPL/AGPL blacklist).

### Stage 5: Integration & Contract Testing
* **Tools:** Pact, Ephemeral Kubernetes Namespaces
* **Process:** Provisions an isolated environment to run database integration tests and verify API backward compatibility.
* **Quality Gate:** Consumer-driven contract tests must pass. Baseline performance metrics recorded.

### Stage 6: Dynamic Analysis (DAST)
* **Tools:** OWASP ZAP
* **Process:** Authenticated scanning against the running test environment using OpenAPI/Swagger specs.
* **Quality Gate:** 0 Critical/High findings from OWASP Top 10. Pipeline blocked on failure.

### Stage 7: Policy & Compliance Gates
* **Tools:** Open Policy Agent (OPA), Kyverno, Cosign
* **Process:** Kubernetes manifests and Terraform configurations are evaluated against RBI Master Direction and PCI-DSS v4.0 rules.
* **Quality Gate:** Container images must be cryptographically signed via Cosign. OPA blocks deployments missing resource limits, network segmentation, or attempting to use privileged containers.

### Stage 8: Deployment & Verification
* **Tools:** ArgoCD, Istio, Kubernetes
* **Process:** GitOps-driven deployment triggering automated Blue-Green and Canary strategies. 
* **Quality Gate:** Automated rollback triggers monitor real-time health (e.g., HTTP 5xx rates > 5%, latency spikes). Dual approvals required for staging to production promotion ensuring Segregation of Duties.
