# KubeShield Enterprise: operations guide

Detailed monitoring, local run and infrastructure notes. See the [README](../README.md) for the overview.

## Kubernetes Security Architecture

The Kubernetes manifests implement the following security controls.

### Container Security

- Non-root container execution
- Read-only root filesystem
- Linux capabilities dropped
- Privilege escalation disabled
- Seccomp RuntimeDefault
- Hardened container configuration

### Workload Security

- Restricted Pod Security Standards
- Dedicated Kubernetes ServiceAccount
- Service account token automount disabled
- Least-privilege RBAC configuration
- Three application replicas

### Network Security

- Default-deny NetworkPolicy manifests
- Explicit application traffic rules
- DNS access rules
- Monitoring traffic rules
- Internal ClusterIP services

**Important limitation:** NetworkPolicy enforcement has not been fully validated in Docker Desktop Kubernetes using a policy-enforcing CNI. Configured policies should not be interpreted as verified network isolation.

## Monitoring and Observability

Prometheus and Grafana are deployed locally using the `kube-prometheus-stack` Helm chart in the `monitoring` namespace.

Three application monitoring targets were verified as UP.

### Prometheus

The application exposes metrics through a dedicated monitoring endpoint and service.

Configuration files:

- `k8s/monitoring/servicemonitor.yaml`
- `k8s/monitoring/values.yaml`

### Grafana

The Grafana dashboard, **KubeShield Enterprise Security Monitoring**, includes:

1. HTTP Requests per Second
2. HTTP Response Latency (P95)
3. HTTP Error Rate
4. Healthy Replicas

Dashboard export:

`k8s/monitoring/grafana-dashboard.json`

The exported dashboard uses Grafana Dashboard API v2. Importing it into another Grafana environment may require compatible provisioning and datasource configuration.

### Next.js Monitoring Dashboard

The Next.js frontend includes:

- Live HTTP traffic metrics
- Historical request throughput chart
- Historical average response latency chart
- Monitoring connection status
- Kubernetes and security information
- CI/CD pipeline overview

The local monitoring API retrieves approximately 60 minutes of historical Prometheus measurements at one-minute intervals.

**Deployment behavior**

| Environment | Monitoring |
|---|---|
| Local development | Live Prometheus integration |
| Public Vercel deployment | Offline fallback |
| AWS EKS | Infrastructure defined but not deployed |

The public dashboard does not expose Prometheus or Kubernetes administration endpoints.


### Public Monitoring with Supabase and Vercel

KubeShield Enterprise provides a public monitoring dashboard hosted on Vercel.

**Monitoring data flow:**

1. Kubernetes runs the KubeShield API using three replicas.
2. Prometheus collects application metrics from the Kubernetes workloads.
3. A PowerShell publisher queries Prometheus and prepares monitoring snapshots.
4. The publisher uploads snapshots to a Supabase PostgreSQL table.
5. The Vercel-hosted Next.js API retrieves the latest snapshot.
6. The public dashboard displays HTTP traffic, response latency, replica health, and monitoring status.

**Live monitoring behavior:**

- The publisher runs approximately every 60 seconds.
- The dashboard refreshes its monitoring data every 15 seconds.
- Snapshots older than three minutes are treated as unavailable.
- The public dashboard remains accessible when local monitoring is offline.
- Fresh monitoring requires the local Kubernetes cluster, Prometheus connection, and publisher to be running.

**Automated Windows startup:**

The `scripts/start-monitoring.ps1` launcher is configured through Windows Task Scheduler to start at user sign-in.

The launcher reads `KUBESHIELD_SUPABASE_KEY` from the Windows User environment variables and executes `scripts/publish-metrics.ps1` repeatedly.

The Supabase secret key must also be configured securely in Vercel as a server-side environment variable.

Never commit credentials or environment-variable values to GitHub.

**Deployment architecture:**

- Kubernetes: Docker Desktop local cluster
- Application monitoring: Prometheus
- Metrics visualization: Grafana and Next.js
- Monitoring data storage: Supabase PostgreSQL
- Public dashboard hosting: Vercel
- Metrics publishing automation: Windows Task Scheduler

The AWS EKS infrastructure is defined separately using Terraform and has not been deployed as part of the public demonstration.

## Run Locally

### Prerequisites

- Python
- Docker Desktop
- Kubernetes enabled in Docker Desktop
- kubectl
- Helm
- Node.js and npm
- Terraform, for infrastructure validation

### Install Python Dependencies

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
```

### Run Tests

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

### Run Security Scans

```powershell
.\.venv\Scripts\python.exe -m bandit -r app -ll
.\.venv\Scripts\python.exe -m pip_audit -r requirements.txt
```

### Build the Docker Image

```powershell
docker build -t kubeshield-enterprise:local .
```

### Verify Kubernetes

```powershell
kubectl get nodes
kubectl get pods -n kubeshield
kubectl get services -n kubeshield
```

### Access Prometheus Locally

```powershell
kubectl port-forward -n monitoring svc/kubeshield-monitoring-kube-prometheus 9090:9090
```

Prometheus is then accessible at:

`http://localhost:9090`

### Start the Frontend

From the repository root:

```powershell
cd frontend
npm install
npm run dev -- --port 3005
```

Open:

`http://localhost:3005`

Live metrics require the Kubernetes application, Prometheus, and the port-forward connection to be running.

These instructions cover verification and access to an existing local deployment. Initial Kubernetes and monitoring installation requires the project's manifests and Helm configuration.

## AWS Infrastructure Design

Terraform configurations define a security-focused AWS environment.

Components include:

- Two-availability-zone VPC architecture
- Public and private subnets
- Private EKS worker nodes
- Private EKS API endpoint
- Amazon ECR repository
- IAM roles and policies
- NAT networking
- VPC Flow Logs
- CloudWatch logging
- KMS encryption

**Deployment status:** AWS infrastructure is defined and statically scanned but has not been deployed.

### Terraform Validation

```powershell
terraform -chdir=terraform init -backend=false
terraform -chdir=terraform validate
```

### Checkov Scanning

```powershell
.\.venv\Scripts\python.exe -c "from checkov.main import Checkov; Checkov().run()" -d terraform --framework terraform --compact
```

AWS infrastructure deployment can incur charges. Local Kubernetes is used for the verified runtime environment.
