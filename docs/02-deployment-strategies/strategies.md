# NovaPay Deployment Strategies: Blue-Green & Canary

## 1. Blue-Green Deployment Architecture
To achieve zero-downtime deployments for major releases, we utilize a Blue-Green strategy powered by Kubernetes and Istio VirtualServices.

### 1.1 Infrastructure Topology
* **Namespaces:** Two identical production environments run simultaneously (`novapay-prod-blue` and `novapay-prod-green`).
* **Shared Data Layer:** Both environments read/write to the same `novapay-shared` database namespace, requiring strict backward-compatible schema changes (Expand-Contract pattern).
* **Session Management:** A distributed Redis 7 cluster prevents session loss during traffic switching.

### 1.2 Traffic Switching Protocol (5-Step Sequence)
1. **Deploy:** New version (Green) is deployed to the idle environment.
2. **Smoke Test:** Internal traffic is routed to Green for synthetic transaction verification.
3. **Connection Draining:** Blue environment stops accepting new connections but allows in-flight requests to complete (up to 5 minutes for payment settlement jobs).
4. **Switch:** Istio VirtualService atomically routes 100% of live ingress traffic from Blue to Green.
5. **Scale Down:** After a 24-hour stabilization period, the old Blue environment is scaled down to save compute costs.

---

## 2. Canary Deployment Strategy
For high-risk microservice updates, we route a small percentage of traffic to the new version, progressively increasing it based on automated statistical analysis.

### 2.1 Four-Phase Rollout Execution
| Phase | Traffic % | Duration | Success Criteria | Auto-Action |
|---|---|---|---|---|
| **Canary** | 1-2% | 15 min | Error rate <0.1%, p99 latency <200ms | Proceed or auto-rollback |
| **Early Adopter** | 5-10% | 30 min | Error rate <0.05%, no critical alerts | Proceed or auto-rollback |
| **Expansion** | 25-50% | 60 min | All SLOs met, no degradation vs baseline | Proceed to full rollout |
| **Full Rollout** | 100% | 24 hr bake | Complete SLO compliance for 24 hours | Mark deployment stable |

### 2.2 Automated Statistical Gating
Promotion between canary phases requires mathematical confidence, not just basic threshold checks:
* **Latency:** Welch's t-test comparing p99 latency of the canary against a rolling 7-day production baseline.
* **Error Rates:** Chi-squared test to detect proportional differences in HTTP 5xx errors.
* **Promotion:** Requires a 95% confidence interval across a multi-metric weighted composite score (latency, errors, and resource saturation).
