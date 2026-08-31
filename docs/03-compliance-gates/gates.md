# NovaPay Compliance Gates & Regulatory Mapping

## 1. Regulatory Framework Mapping
This pipeline enforces strict compliance with the following regulatory frameworks:
* **RBI Master Direction on IT Risk:** Sections 4 (Change Management), 5 (Vulnerability Assessment), and 6 (Audit Trails).
* **PCI-DSS v4.0:** Requirements 6.2 (Bespoke Software Security), 6.3 (Security Vulnerabilities), and 6.5 (Change Management).

## 2. Automated Quality and Security Gates
Every code change must pass these 6 automated gates before reaching production.

### Gate 1: Static Application Security Testing (SAST)
* **Tool:** SonarQube
* **Threshold:** 0 Critical, <=2 High vulnerabilities. Minimum 80% code coverage.
* **Failure Action:** Pipeline blocks automatically. Auto-tickets created.
* **Exception Process:** CISO approval required within 24 hours.
* **Regulatory Map:** RBI Section 5.1, PCI-DSS Req 6.2.

### Gate 2: Container Dependency Scanning
* **Tool:** Trivy
* **Threshold:** 0 Critical CVEs. Pipeline blocks if CVSS >= 9.0. SBOM generation mandatory.
* **Failure Action:** Pipeline blocks. 72-hour remediation window initiated.
* **Regulatory Map:** PCI-DSS Req 6.3.

### Gate 3: Dynamic Application Security Testing (DAST)
* **Tool:** OWASP ZAP
* **Threshold:** 0 Critical/High findings from OWASP Top 10.
* **Exception Process:** Risk acceptance form signed by Technology Risk Committee (TRC).
* **Regulatory Map:** RBI Section 5.1.

### Gate 4: License Compliance
* **Tool:** FOSSA / Scancode
* **Threshold:** Zero GPL, AGPL, or SSPL dependencies allowed.
* **Exception Process:** Legal team sign-off required for exemptions.

### Gate 5: Infrastructure Policy (Policy-as-Code)
* **Tool:** OPA / Kyverno
* **Threshold:** 100% compliance with Kubernetes admission policies (e.g., no privileged containers).
* **Failure Action:** Deployment rejected by admission controller. Dual approval required to override.
* **Regulatory Map:** RBI Section 4.3 (Segregation of Duties).

### Gate 6: Infrastructure as Code (IaC) Scanning
* **Tool:** Checkov / Terraform
* **Threshold:** No missing resource limits or unencrypted storage volumes.
* **Exception Process:** Tech Lead exemption with documented justification.
