# Tools Used in This Project

This project uses a mix of local development tools, infrastructure tools, Kubernetes tools, observability tools, and AIOps tools. The list below explains what each tool does and why it is included in this repository.

## Core Development Tools

| Tool | Where It Is Used | Why It Is Used |
|------|------------------|----------------|
| Git | Source control for the whole repository | Tracks changes, supports branching and pull requests, and is the source of truth for the GitOps workflow. |
| Docker | `projects/boutique-microservices/` and local development | Packages each microservice into a container so the full stack can run consistently on any machine. |
| Docker Compose | `projects/boutique-microservices/docker-compose.yml` | Starts the local microservices, database, and monitoring stack together for fast development and testing. |
| Node.js | Backend services and frontend development | Runs the React frontend and the Node.js microservices that power the boutique application. |
| npm | JavaScript package management | Installs dependencies and runs the project scripts for local development and service startup. |
| Python | `projects/aiops-assistant/` and Lambda functions | Powers the AIOps assistant, Streamlit UI, and AWS Lambda handlers that fetch logs, metrics, and health data. |

## Infrastructure and Deployment Tools

| Tool | Where It Is Used | Why It Is Used |
|------|------------------|----------------|
| Terraform | `projects/Infrastructure/` | Provisions AWS infrastructure such as the VPC, EKS cluster, node group, and ECR repositories in a repeatable way. |
| AWS CLI | AWS deployment and troubleshooting | Authenticates against AWS, updates kubeconfig, verifies identities, and supports Terraform and EKS workflows. |
| kubectl | Kubernetes deployment and debugging | Applies manifests, checks pod status, inspects logs, and forwards ports into the cluster. |
| Helm | EKS add-ons and monitoring stack | Installs and manages packaged Kubernetes software such as Prometheus, Grafana, and Fluent Bit. |
| Kustomize | `gitops/kustomization.yml` | Combines and overlays Kubernetes manifests so GitOps can deploy a single managed configuration. |
| ArgoCD | `gitops/argo-cd.yml` and the `argocd` namespace | Continuously syncs the cluster from the Git repository so Git remains the source of truth. |
| AWS EKS | Target Kubernetes platform | Hosts the production-style application cluster with the boutique services, ArgoCD, and monitoring workloads. |
| AWS ECR | Container image registry | Stores built images for each microservice so Kubernetes can pull versioned application artifacts. |
| IAM setup script | `projects/aiops-assistant/setup-iam.sh` | Creates the IAM permissions needed by the Bedrock agent and Lambda functions without manual console work. |

## Application Runtime Tools

| Tool | Where It Is Used | Why It Is Used |
|------|------------------|----------------|
| PostgreSQL | `projects/boutique-microservices/database/` and Kubernetes manifests | Stores the application data for auth, products, orders, and users in separate databases. |
| Nginx | Frontend container and Kubernetes serving layer | Serves the React build efficiently and handles static content for the browser UI. |
| Streamlit | `projects/aiops-assistant/app.py` | Provides a simple web UI for the AI-powered SRE assistant so users can query system health. |
| AWS Lambda | `projects/aiops-assistant/lambda/*/lambda_function.py` | Runs small event-driven functions that fetch metrics, logs, and health data on demand for the assistant. |

## Observability Tools

| Tool | Where It Is Used | Why It Is Used |
|------|------------------|----------------|
| Prometheus | `gitops/k8s/` and `projects/boutique-microservices/` | Collects service and cluster metrics so the system can be monitored and alerted on. |
| Grafana | `gitops/k8s/grafana-dashboard.yml` and the monitoring namespace | Visualizes application and infrastructure metrics in dashboards that are easier to read than raw time-series data. |
| CloudWatch | AWS monitoring for EKS and Bedrock integration | Centralizes logs and metrics from AWS services and makes them available to the AIOps assistant. |
| Fluent Bit | EKS logging pipeline | Ships container logs from the cluster into CloudWatch for centralized troubleshooting. |

## AIOps and AI Tools

| Tool | Where It Is Used | Why It Is Used |
|------|------------------|----------------|
| AWS Bedrock | `projects/aiops-assistant/` | Powers the Kira assistant with a foundation model so it can reason over incidents and suggest fixes. |
| Claude Code | Documentation and assistant workflow | Supports AI-assisted development and is referenced in the learning path as part of the workflow. |
| MCP Servers | Assistant tooling workflow | Extend the AI assistant with structured project knowledge and safer tool access. |

## Supporting CLI and Workflow Tools

| Tool | Where It Is Used | Why It Is Used |
|------|------------------|----------------|
| Bash / shell scripts | `*.sh` files across the repo | Automate setup, deployment, cleanup, and local environment tasks. |
| GitHub Actions | `.github/workflows/ci.yml` | Builds and pushes container images, then updates manifests as part of the CI/CD pipeline. |

## Why These Tools Matter Together

The project is designed as an end-to-end DevOps learning system, so each tool has a distinct role:

- Docker and Docker Compose make local development consistent and portable.
- Terraform, AWS CLI, kubectl, Helm, Kustomize, and ArgoCD move the application from code to cloud infrastructure and keep deployment declarative.
- Prometheus, Grafana, Fluent Bit, and CloudWatch provide the observability layer needed to operate the system.
- AWS Bedrock, Lambda, Python, and Streamlit form the AIOps assistant that analyzes incidents and improves response time.
- Git and GitHub Actions tie everything together with source control and automation.

If you want, this file can also be expanded into a stricter format with sections for required, optional, and per-environment tools.
