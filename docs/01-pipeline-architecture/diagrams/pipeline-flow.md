# CI/CD Pipeline Architecture Diagram

```mermaid
graph TD
    %% Trigger Phase
    A[Developer Pushes to main] -->|Webhook| B(Stage 1: Source Control & Trigger)
    B -->|Code Review & Signed Commits| C(Stage 2: Build & Compilation)
    
    %% Build Phase
    C -->|SemVer Artifact Generated| D{Quality Gate: Unit Tests >80%}
    D -- Pass --> E
    D -- Fail --> Z[Pipeline Blocked / Alert Dev]

    %% Parallel Scanning Phase
    subgraph Parallel Security Scans
        E(Stage 3: SAST - SonarQube)
        F(Stage 4: Container & Dependency Scan - Trivy)
    end
    
    D -- Pass --> F
    
    E --> G{Gate: 0 Critical, <2 High}
    F --> H{Gate: 0 Critical CVEs, No GPL}
    
    G -- Pass --> I
    H -- Pass --> I
    G -- Fail --> Z
    H -- Fail --> Z

    %% Testing Phase
    I(Stage 5: Integration & Contract Testing) --> J{Gate: Pact Tests Pass}
    J -- Pass --> K(Stage 6: Dynamic Analysis - DAST)
    J -- Fail --> Z
    
    K --> L{Gate: 0 OWASP Critical/High}
    L -- Pass --> M
    L -- Fail --> Z

    %% Compliance and Deployment Phase
    M(Stage 7: Policy & Compliance Gates) -->|OPA / Kyverno Checks| N{Gate: RBI/PCI-DSS Rules Pass}
    N -- Fail --> Z
    N -- Pass --> O(Stage 8: Deployment & Verification)
    
    O -->|ArgoCD & Istio| P[Blue-Green / Canary Rollout]
    P --> Q{Gate: Auto-Rollback Metrics}
    Q -- Health OK --> R[Production Deployment Complete]
    Q -- Degradation --> S[Automated Rollback Triggered]
