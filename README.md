# ForgeOps

<img width="1091" height="588" alt="Screenshot 2026-12-05 at 3 13 35 PM" src="https://github.com/user-attachments/assets/bd42cda7-30f4-47ec-95a1-6853d6239e67" />

### A GitOps-Driven Self-Service Kubernetes Platform

ForgeOps is a Kubernetes-based platform engineering project designed to standardize application deployments across development, UAT, and production environments.

It brings together Infrastructure as Code, CI/CD, GitOps, progressive delivery, and observability to establish a repeatable deployment workflow. Application teams can manage deployment configuration through Git, while ArgoCD continuously reconciles the desired state with the Kubernetes cluster.

The platform incorporates automated image builds and security scanning, environment-specific deployment policies, canary releases, and automated rollback based on application health and service-level indicators.

## Architecture Overview

The deployment workflow follows a Git-driven approach:

1. Developers push application changes to GitHub.
2. GitHub Actions executes tests, builds container images, and performs vulnerability scanning using Trivy.
3. Approved images are published to GitHub Container Registry (GHCR).
4. The GitOps repository is updated with the new image version.
5. ArgoCD detects configuration changes and reconciles the Kubernetes cluster.
6. Argo Rollouts manages progressive delivery and evaluates canary deployments.
7. Prometheus, Grafana, Alertmanager, and Loki provide monitoring, alerting, and centralized logging.

Infrastructure provisioning is managed through Terraform, with AWS resources supporting the optional cloud deployment.

## Key Engineering Capabilities

**GitOps-Based Deployment**
- Declarative Kubernetes deployments managed through Git.
- Automated synchronization and self-healing with ArgoCD.
- ApplicationSet-based management of multiple applications and environments.
- Git-based deployment history and configuration traceability.

**Infrastructure as Code**
- AWS infrastructure provisioning using Terraform.
- Reproducible infrastructure deployment and teardown.
- Remote Terraform state management.
- GitHub Actions authentication to AWS using OIDC instead of long-lived access keys.

**Progressive Delivery**
- Helm-based application packaging.
- Environment-specific configuration for Dev, UAT, and Production.
- Canary deployments using Argo Rollouts.
- Automated promotion and rollback based on deployment health.

**Observability and Reliability**
- Metrics collection using Prometheus.
- Dashboards and service health visualization through Grafana.
- Alerting through Alertmanager.
- Centralized log aggregation using Loki.
- Service-level objectives (SLOs) and error-budget burn-rate alerting.

**Security and Governance**
- Container image vulnerability scanning with Trivy.
- Kubernetes RBAC and namespace isolation.
- Resource quotas and LimitRanges.
- Network policies and Pod Security controls.
- Protected deployment workflows and controlled production promotion.

## Technology Stack

| Area | Technologies |
|---|---|
| Containerization | Docker |
| Orchestration | Kubernetes, k3d, k3s |
| Infrastructure as Code | Terraform, AWS |
| CI/CD | GitHub Actions |
| GitOps | ArgoCD, ApplicationSets |
| Deployment Packaging | Helm |
| Progressive Delivery | Argo Rollouts |
| Container Registry | GitHub Container Registry |
| Monitoring | Prometheus, Grafana |
| Alerting | Alertmanager |
| Logging | Loki, Promtail |
| Security | Trivy, RBAC, NetworkPolicy, Pod Security |
| Application | Python, FastAPI |

## Reliability and Failure Testing

The platform includes deliberate failure scenarios to validate recovery and operational behavior.

| Scenario | Expected Behaviour |
|---|---|
| Pod termination | Kubernetes recreates the failed pod |
| Invalid container image | Deployment fails without replacing the healthy version |
| Unhealthy release | Canary analysis triggers rollback |
| Configuration drift | ArgoCD reconciles the cluster with Git |
| Node disruption | Workloads are rescheduled where capacity permits |
| GitOps controller outage | Existing workloads continue running |
| Infrastructure teardown | Platform can be rebuilt from Terraform and Git |

Actual recovery times, rollback times, and availability measurements should be documented as they are tested.

## Engineering Focus

ForgeOps focuses on reducing deployment dependencies, improving release consistency, and making infrastructure and application delivery reproducible.

The central design principle is that Git remains the source of truth for infrastructure and application configuration, while automated controllers handle reconciliation and deployment operations.

## License

MIT License
