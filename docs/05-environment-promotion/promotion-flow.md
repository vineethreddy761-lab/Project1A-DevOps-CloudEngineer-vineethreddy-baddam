# NovaPay Environment Promotion Workflow

## 1. Environment Topology
NovaPay utilizes a strict 3-tier environment architecture driven by GitOps (ArgoCD).

| Environment | Purpose | Kubernetes Cluster | Deployment Trigger |
|---|---|---|---|
| **Development** | Feature testing, unit tests | `novapay-cluster-dev` | Automatic on PR merge to `main` |
| **Staging** | DAST, Contract Testing, Load | `novapay-cluster-stg` | Automatic after Dev tests pass |
| **Production** | Live customer traffic | `novapay-cluster-prod` | Manual trigger after CAB approval |

## 2. The GitOps Promotion Lifecycle

### Stage 1: Continuous Integration (App Repo)
1. Developer opens PR. CI pipeline runs unit tests, SAST, and image build.
2. PR is merged into `main`.
3. CI pipeline generates a new Docker image (`novapay-app:v1.2.0`), signs it via Cosign, and pushes it to the registry.

### Stage 2: Development & Staging Rollout (Manifest Repo)
1. CI pipeline automatically updates the `k8s-manifests` repository, changing the Dev deployment image tag to `v1.2.0`.
2. ArgoCD detects the change and syncs the Dev cluster.
3. Automated integration tests run against Dev. If successful, CI updates the Staging manifests.
4. ArgoCD syncs the Staging cluster. DAST and Load tests execute.

### Stage 3: Production Promotion (Change Advisory Board)
1. A release candidate PR is automatically generated against the `prod` branch of the manifest repository.
2. **Hard Gate:** The Change Advisory Board (CAB) reviews the audit trail, SAST reports, and staging load test results.
3. A designated release manager clicks "Approve and Merge" on the PR.
4. ArgoCD syncs the Production cluster, initiating the automated Blue-Green traffic switch.
