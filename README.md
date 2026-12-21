# KubeShield Enterprise

**Cloud-native Kubernetes security: a hardened workload running on Kubernetes, a DevSecOps pipeline that scans code, dependencies, infrastructure and images on every push, live Prometheus/Grafana observability, and a web platform with five security configuration scanners.**

[![KubeShield Security CI](https://github.com/S18-01/KubeShield-Enterprise/actions/workflows/security-ci.yml/badge.svg)](https://github.com/S18-01/KubeShield-Enterprise/actions/workflows/security-ci.yml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-hardened-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-AWS%20EKS-7B42BC?logo=terraform&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-0%20HIGH%2FCRITICAL-1904DA)
![Checkov](https://img.shields.io/badge/Checkov-125%20passed-4CAF50)
![License](https://img.shields.io/badge/License-MIT-green)

### ▶ [Live dashboard and scanner demo](https://kube-shield-enterprise.vercel.app)

[![KubeShield Enterprise live demo](docs/screenshot.jpg)](https://kube-shield-enterprise.vercel.app)

---

## Highlights

- **Hardened workloads:** non-root containers, read-only root filesystem, all Linux capabilities dropped, no privilege escalation, seccomp `RuntimeDefault`, restricted Pod Security Standards, dedicated ServiceAccount with token automount disabled, least-privilege RBAC.
- **Network segmentation:** default-deny NetworkPolicies with explicit app, DNS and monitoring rules.
- **DevSecOps CI:** pytest → Bandit (SAST) → pip-audit (dependencies) → Checkov (Terraform) → Docker build → Trivy (image) on every push and PR.
- **Observability:** Prometheus scrapes 3 replicas via ServiceMonitor. Grafana tracks requests/sec, P95 latency, error rate and healthy replicas.
- **Secure AWS design in Terraform:** private EKS API endpoint and worker nodes across 2 AZs, ECR, KMS encryption, VPC Flow Logs, CloudWatch.
- **Security scanning platform:** scans Kubernetes YAML, Dockerfiles, Terraform, AWS IAM policies and dependencies (via OSV), with scores, severity breakdowns and remediation guidance.

## Architecture

```mermaid
flowchart TD
    subgraph CI["GitHub Actions"]
        T[pytest] --> B[Bandit] --> P[pip-audit] --> C[Checkov] --> D[Docker build] --> V[Trivy]
    end
    subgraph K8S["Kubernetes (namespace: kubeshield)"]
        S[ClusterIP Service] --> A1[Flask API pod]
        S --> A2[Flask API pod]
        S --> A3[Flask API pod]
    end
    D -. image .-> K8S
    K8S -->|metrics| PR[Prometheus]
    PR --> G[Grafana]
    PR --> PUB[Metrics publisher] --> SB[(Supabase)]
    SB --> UI[Next.js dashboard on Vercel]
    UI --> SC[5 config scanners]
```

More detail: [architecture and security design](docs/architecture.md) · [diagram](docs/architecture-diagram.md) · [operations guide](docs/operations.md)

## Security scanners

| Scanner | Input | Finds |
|---|---|---|
| Kubernetes | `.yaml` / `.yml` | Privileged or root containers, host networking, `latest` image tags, public exposure |
| Dockerfile | `Dockerfile` | Root execution, unpinned base images, unsafe build steps |
| Terraform | `.tf` | Selected misconfigurations and public exposure |
| AWS IAM | `.json` | Wildcard actions and resources, overly broad policies |
| Dependencies | `requirements.txt`, `package.json` | Known CVEs via the OSV database |

The public **Demo Lab** runs on read-only examples. The authenticated **Security Portal** scans your own files and saves private history (Supabase auth).

## Verification results

| Check | Result |
|---|---|
| pytest | 16 passed |
| Bandit | 0 issues |
| pip-audit | No known vulnerabilities |
| Checkov (Terraform) | 125 passed, 0 failed, 4 skipped with documented justification |
| Trivy (container image) | 0 HIGH / CRITICAL |
| Prometheus | 3/3 targets UP |
| Next.js | Production build passes |

These are snapshots from verification runs. CI re-runs the scans on every change.

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt

python -m pytest -v                    # tests
bandit -r app -ll                      # SAST
pip-audit -r requirements.txt          # dependency CVEs
docker build -t kubeshield-enterprise:local .
terraform -chdir=terraform init -backend=false && terraform -chdir=terraform validate
```

Deploy to a local cluster (e.g. Docker Desktop Kubernetes), then start the dashboard:

```bash
kubectl apply -f k8s/security/
cd frontend && npm install && npm run dev -- --port 3005
```

See the [operations guide](docs/operations.md) for monitoring setup, Prometheus port-forwarding and the public metrics publisher.

## Tech stack

**App:** Python, Flask, Gunicorn · **Frontend:** Next.js, TypeScript, Tailwind, Recharts · **Containers:** Docker, Kubernetes, Helm · **Observability:** Prometheus, Grafana · **IaC:** Terraform (AWS EKS, ECR, VPC, IAM, KMS) · **Security:** Trivy, Checkov, Bandit, pip-audit, OSV · **Platform:** Vercel, Supabase, GitHub Actions

## Scope and limitations

- Runs on a local Kubernetes cluster. The AWS EKS environment is Terraform-defined and scanned but **not deployed** (to avoid cost).
- NetworkPolicy enforcement hasn't been validated with a policy-enforcing CNI, so the policies are configured but network isolation isn't verified.
- Scanners are rule-based. A score of 100 means no implemented check fired, not that a configuration is secure.
- Roadmap: deploy EKS, validate NetworkPolicies with Calico/Cilium, and add image signing and admission control (Cosign + Kyverno).

## Author

**Siddharth Muragundla**, M.Eng. Cybersecurity, University of Maryland, College Park
[Portfolio](https://siddharth-muragundla.vercel.app) · [LinkedIn](https://www.linkedin.com/in/siddhum) · [GitHub](https://github.com/S18-01)

## License

[MIT](LICENSE)
