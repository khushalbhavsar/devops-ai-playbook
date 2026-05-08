# DevOps + AIOps Series: Complete Project Guide

> A production-grade end-to-end DevOps project with AIOps integration. Build, deploy, monitor, and automate a microservices e-commerce platform from localhost to AWS EKS with full CI/CD, GitOps, observability, and AI-powered incident response.

---

## 🎯 Project Overview

This project demonstrates how modern DevOps engineers build, deploy, and operate distributed systems. It's a **real-world learning journey** that takes you from microservices development all the way to production cloud infrastructure with AI-assisted operations.

**What you'll learn:**
- Microservices architecture and communication patterns
- Docker containerization and Docker Compose orchestration
- Kubernetes deployment and scaling on AWS EKS
- Infrastructure-as-Code with Terraform
- CI/CD automation with GitHub Actions
- GitOps workflows with ArgoCD
- Observability: Prometheus, Grafana, and CloudWatch
- AIOps: AI-powered incident detection and response with AWS Bedrock

---

## 📋 Quick Navigation

- **[Project Architecture](#project-architecture)** — System design & deployment diagrams
- **[Repository Structure](#repository-structure)** — File organization
- **[Services Overview](#services-overview)** — 7 microservices + infrastructure
- **[Quick Start](#quick-start-local-development)** — Local development in 5 minutes
- **[AWS Deployment](#deployment-to-aws)** — Complete cloud setup guide
- **[CI/CD Pipeline](#cicd-pipeline)** — Automated builds and deployments
- **[Observability](#observability-stack)** — Prometheus, Grafana, CloudWatch
- **[AIOps Integration](#aiops-integration)** — Kira AI-powered SRE assistant
- **[Learning Path](#learning-path)** — Structured 4-part educational guide
- **[Troubleshooting](#troubleshooting)** — Common issues and solutions

---

## 🏗️ Project Architecture

### System Design Overview

```mermaid
flowchart TB
  FE[Frontend\nPort 3000] --> GW[Gateway\nPort 3001]
  GW --> AUTH[Auth\nPort 3002]
  GW --> PROD[Product Service\nPort 3003]
  GW --> USER[User Service\nPort 3006]
  AUTH --> ORDER[Order Service\nPort 3004]
  PROD --> ORDERS[Orders\nPort 3005]
  ORDER --> PG[(PostgreSQL\nPort 5432)]

  subgraph "Monitoring Stack"
    GRAFANA[Grafana\nPort 8080] --> PROM[Prometheus\nPort 9090]
  end

  subgraph "AIOps Integration (AWS)"
    KIRA[Kira Agent] --> BEDROCK[Bedrock]
    BEDROCK --> CLOUDWATCH[CloudWatch]
  end
```

### AWS EKS Deployment Architecture

```mermaid
flowchart TB
  subgraph AWS["AWS Account"]
    subgraph VPC["VPC (3 AZs: us-east-1a/b/c)"]
      subgraph EKS["EKS Cluster (K8s 1.34)"]
        BOUTIQUE["boutique namespace\n(7 services + database)"]
        ARGO["argocd namespace\n(GitOps controller)"]
        MON["monitoring namespace\n(Prometheus + Grafana)"]
        CWNS["amazon-cloudwatch namespace\n(Fluent Bit)"]
      end
      NG["Node Group\n(m7i-flex.large, 1-2 nodes)"] --> EKS
      EKS --> LB["Load Balancers"]
    end

    ECR["ECR Repositories\n(7 total, one per service)"] --> EKS
    EKS --> CW["CloudWatch\n(Logs + Metrics)"]
    BED["AWS Bedrock\n(Kira Agent + 3 Lambda functions)"] --> CW
  end
```

---

## 📁 Repository Structure

```
devops-ai-playbook/
├── README.md                          # This file
├── CLAUDE.md                          # Safe execution mode guidelines
│
├── docs/                              # Educational content
│   ├── part1-system-design.md        # 12 system design pillars
│   ├── part1-beginner-concepts.md    # DevOps fundamentals
│   ├── part2-workflow.md             # End-to-end workflow
│   ├── claude-setup.md               # AI assistant configuration
│   └── assets/                       # Diagrams and images
│
├── projects/                          # Implementation
│   ├── README.md                      # Deployment guide
│   ├── Issues.md                      # Intentional learning issues
│   │
│   ├── boutique-microservices/        # 7 services + database
│   │   ├── docker-compose.yml
│   │   ├── package.json
│   │   ├── frontend/                  # React UI
│   │   ├── gateway/                   # API Gateway
│   │   ├── auth-service/              # Authentication
│   │   ├── product-service/           # Product Catalog
│   │   ├── order-service/             # Shopping Cart
│   │   ├── orders-service/            # Order History
│   │   ├── user-service/              # User Profiles
│   │   ├── config/                    # Shared config
│   │   └── seed/                      # Database seed
│   │
│   ├── Infrastructure/                # Terraform (VPC, EKS, ECR)
│   │   ├── main.tf
│   │   ├── ecr.tf
│   │   ├── helm.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── aiops-assistant/               # Kira Agent (AWS Bedrock)
│       ├── app.py                     # Streamlit UI
│       ├── deploy.sh                  # Deployment script
│       ├── setup-iam.sh               # IAM setup
│       ├── lambda/                    # 3 Lambda functions
│       ├── schemas/                   # OpenAPI schemas
│       └── scripts/                   # Test data generation
│
├── gitops/                            # GitOps Configuration
│   ├── argo-cd.yml                    # ArgoCD Application
│   ├── kustomization.yml
│   ├── namespace.yml
│   ├── secrets.yml
│   └── k8s/                           # Kubernetes manifests
│       ├── backend/                   # 7 services
│       ├── frontend/
│       ├── database/
│       └── grafana-dashboard.yml
│
└── .github/
    └── workflows/
        └── ci.yml                     # GitHub Actions pipeline
```

---

## 🛠️ Services Overview

### Backend Services (7 microservices)

| Service | Port | Language | Purpose | Database |
|---------|------|----------|---------|----------|
| **Frontend** | 3000 | React | E-commerce UI | None |
| **Gateway** | 3001 | Node.js | API routing & rate limiting | None |
| **Auth Service** | 3002 | Node.js | Login/registration | auth_db |
| **Product Service** | 3003 | Node.js | Product catalog & inventory | products_db |
| **Order Service** | 3004 | Node.js | Shopping cart & checkout | orders_db |
| **Orders Service** | 3005 | Node.js | Order history & tracking | orders_db |
| **User Service** | 3006 | Node.js | User profiles & settings | users_db |

### Infrastructure Services

| Service | Port | Purpose |
|---------|------|---------|
| **PostgreSQL** | 5432 | Multi-database (auth, products, orders, users) |
| **Prometheus** | 9090 | Metrics collection |
| **Grafana** | 8080 | Visualization & dashboards |
| **ArgoCD** | 8443 | GitOps sync controller |
| **Fluent Bit** | - | Log forwarding to CloudWatch |
| **Kira (Bedrock Agent)** | 8501 | AI-powered SRE assistant |

---

## 🔧 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18, Nginx |
| **Backend** | Node.js 18+, Express.js |
| **Database** | PostgreSQL 15 |
| **Containers** | Docker, Docker Compose |
| **Orchestration** | Kubernetes 1.34 (AWS EKS) |
| **Registry** | AWS ECR |
| **Infrastructure** | Terraform |
| **CI/CD** | GitHub Actions |
| **GitOps** | ArgoCD + Kustomize |
| **Metrics** | Prometheus |
| **Visualization** | Grafana |
| **Logs** | CloudWatch + Fluent Bit |
| **AIOps** | AWS Bedrock + Lambda |
| **AI Assistant** | Claude Code + MCP Servers |

---

## 📦 Prerequisites

### Local Development
- Docker Desktop (latest) — [Download](https://www.docker.com/products/docker-desktop/)
- Node.js 18+ — [Download](https://nodejs.org/)
- Git
- (Optional) VS Code with Copilot extension

### AWS Deployment
- AWS Account with full permissions
- AWS CLI v2 — [Install](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
- kubectl — [Install](https://kubernetes.io/docs/tasks/tools/)
- Terraform 1.5+ — [Download](https://developer.hashicorp.com/terraform/install)
- Helm 3+ — [Install](https://helm.sh/docs/intro/install/)

### Verify Setup
```bash
docker --version        # Docker 24.0+
node --version         # Node 18+
aws --version          # AWS CLI 2.x
kubectl version        # Latest
terraform --version    # 1.5+
helm version           # 3.0+
```

---

## 🚀 Quick Start: Local Development

### 1️⃣ Clone Repository
```bash
git clone https://github.com/yourusername/devops-ai-playbook.git
cd devops-ai-playbook/projects/boutique-microservices
```

### 2️⃣ Start with Docker Compose
```bash
docker-compose -f docker-compose.yml up -d
```

This launches: 7 services + PostgreSQL + Prometheus = 9 containers

### 3️⃣ Verify All Services
```bash
docker ps
```

Expected: 9 containers in `Up` state

### 4️⃣ Access the Application

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Gateway Metrics | http://localhost:3001/metrics |
| Grafana | http://localhost:8080 (admin/admin) |
| Prometheus | http://localhost:9090 |

### 5️⃣ Run Without Docker (Node.js)
```bash
npm install
npm run dev              # All services
npm run dev:backend     # Backend only
npm run dev:frontend    # Frontend only
```

### 6️⃣ Stop Services
```bash
docker-compose down
```

---

## ☁️ Deployment to AWS

### Phase 1: Infrastructure Setup

#### Step 1: Configure AWS CLI
```bash
aws configure
# Enter: Access Key, Secret Key, region (us-east-1), output (json)

# Verify
aws sts get-caller-identity
```

#### Step 2: Apply Terraform
```bash
cd projects/Infrastructure
terraform init
terraform plan       # Review resources
terraform apply --auto-approve
```

⏱️ **Waits 15-20 minutes** for EKS cluster creation

#### Step 3: Connect to Cluster
```bash
aws eks update-kubeconfig --region us-east-1 --name eks-cluster

# Verify
kubectl cluster-info
kubectl get nodes
```

### Phase 2: Deploy Application

#### Step 1: Create Namespace & Secrets
```bash
kubectl apply -f gitops/namespace.yml
kubectl apply -f gitops/secrets.yml
```

#### Step 2: Deploy All Services
```bash
kubectl apply -k gitops/
```

#### Step 3: Wait for Pods
```bash
kubectl get pods -n boutique
# Wait for "Running" status
```

#### Step 4: Restore Database
```bash
kubectl apply -f gitops/k8s/database/restore-job.yml

# Monitor
kubectl get pods -n boutique -l job-name=boutique-db-restore
# Wait for "Completed"
```

#### Step 5: Access Application
```bash
kubectl port-forward svc/frontend 3000:3000 -n boutique &
kubectl port-forward svc/kube-prometheus-stack-grafana 8080:80 -n monitoring &
```

Open: http://localhost:3000

---

## 🔄 CI/CD Pipeline

### How It Works
```
git push to main
    ↓
GitHub Actions triggered
    ├─ build-and-push (7 services in parallel)
    │  └─ Build & push to ECR
    ↓
update-manifests
    └─ Update image tags in gitops/k8s/
    ↓
ArgoCD detects changes
    └─ Syncs to cluster
```

### Setup GitHub Secrets

Go to **GitHub repo → Settings → Secrets and variables → Actions**:

| Secret | Value |
|--------|-------|
| AWS_ACCESS_KEY_ID | From IAM |
| AWS_SECRET_ACCESS_KEY | From IAM |
| AWS_REGION | us-east-1 |
| AWS_ACCOUNT_ID | From `aws sts get-caller-identity` |

### Trigger Pipeline
```bash
git add .
git commit -m "Update service"
git push origin main
```

View status: **GitHub → Actions tab**

---

## 🔀 GitOps with ArgoCD

### What is GitOps?
Git = **Single source of truth** for infrastructure. Push to `gitops/` → Auto-syncs to cluster.

### Access ArgoCD UI
```bash
kubectl port-forward svc/argocd-server 8443:443 -n argocd &
```

Open: https://localhost:8443

Get password:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

Username: `admin`

---

## 📊 Observability Stack

### Prometheus: Metrics
```bash
kubectl port-forward svc/kube-prometheus-stack-prometheus 9090:9090 -n monitoring &
```
Open: http://localhost:9090

### Grafana: Dashboards
```bash
kubectl port-forward svc/kube-prometheus-stack-grafana 8080:80 -n monitoring &
```
Open: http://localhost:8080

**Pre-loaded Dashboard:** "Boutique Microservices" with panels for:
- Request rate, response time, error rate
- CPU/memory usage per pod
- Pod health & restart count
- Service availability

### CloudWatch Logs
```bash
# Enable Fluent Bit
helm repo add aws https://aws.github.io/eks-charts
helm upgrade --install aws-for-fluent-bit aws/aws-for-fluent-bit \
  --namespace amazon-cloudwatch --create-namespace \
  --set cloudWatch.enabled=true \
  --set cloudWatch.region=us-east-1 \
  --set cloudWatch.logGroupName=/eks/boutique/pods
```

View: AWS Console → **CloudWatch → Log groups → /eks/boutique/pods**

---

## 🤖 AIOps Integration: Kira Agent

### What is Kira?
AI-powered SRE assistant that:
- Queries CloudWatch Logs
- Fetches Prometheus metrics
- Checks EKS cluster health
- Analyzes with Claude AI
- Recommends fixes

### Setup

#### Step 1: Enable Bedrock
AWS Console → **Bedrock → Model access** → Enable Claude 3 Opus

#### Step 2: Create IAM Roles
```bash
cd projects/aiops-assistant
chmod +x setup-iam.sh
./setup-iam.sh
```

#### Step 3: Create 3 Lambda Functions
AWS Console → **Lambda** → Create:
1. `aiops-fetch-logs` (fetch_logs/lambda_function.py)
2. `aiops-fetch-metrics` (fetch_metrics/lambda_function.py)
3. `aiops-fetch-health` (fetch_health/lambda_function.py)

Update Prometheus URL in each:
```python
PROMETHEUS_URL = "http://<YOUR_PROMETHEUS_ELB>:9090"
```

Get ELB:
```bash
kubectl get svc kube-prometheus-stack-prometheus -n monitoring
```

#### Step 4: Deploy Bedrock Agent
```bash
chmod +x deploy.sh
./deploy.sh
```

Save the **Agent ID** printed.

#### Step 5: Run Streamlit UI
```bash
cp .env.example .env
```

Edit `.env`:
```env
AWS_REGION=us-east-1
BEDROCK_AGENT_ID=<YOUR_AGENT_ID>
BEDROCK_AGENT_ALIAS_ID=TSTALIASID
```

```bash
pip install -r requirements.txt
streamlit run app.py
```

Open: http://localhost:8501

### Example Queries
- "Why are we seeing 503 errors?"
- "Is CPU usage high across services?"
- "Check database connections"
- "Are all pods healthy?"
- "What are the most frequent errors?"

---

## 📚 Learning Path

**Part 0: Prerequisites**
- CLAUDE.md — Safe AWS execution
- part1-beginner-concepts.md — DevOps fundamentals

**Part 1: System Design**
- part1-system-design.md — 12 core pillars

**Part 2: Workflow**
- part2-workflow.md — Code → CI → CD → Prod → AIOps

**Part 3: Implementation**
- Local: Docker Compose
- Cloud: Terraform → EKS → CI/CD → ArgoCD → Observability

**Part 4: AIOps**
- Deploy Kira agent
- Test incident scenarios

**Bonus: Troubleshooting**
- projects/Issues.md — Debug production scenarios

---

## 🐛 Troubleshooting

### Docker Issues
```bash
# Clean up
docker-compose down -v

# Restart
docker-compose up -d
```

### Kubernetes Issues
```bash
# Pod logs
kubectl logs -n boutique <pod-name>

# Pod status
kubectl describe pod -n boutique <pod-name>

# Database restore
kubectl logs -n boutique -l job-name=boutique-db-restore
```

### AWS Issues
```bash
# Check credentials
aws sts get-caller-identity

# Terraform debugging
terraform apply 2>&1 | tail -20

# ArgoCD sync
kubectl patch application -n argocd boutique \
  -p '{"metadata":{"finalizers":null}}'
```

### AIOps Issues
```bash
# Verify .env
cat .env | grep BEDROCK_AGENT_ID

# Restart Streamlit
pkill -f "streamlit run app.py"
streamlit run app.py
```

---

## 🧹 Cleanup

### Local
```bash
cd projects/boutique-microservices
docker-compose down -v
```

### AWS (⚠️ Deletes Everything)
```bash
cd projects/Infrastructure
terraform destroy --auto-approve
```

---

## 🤝 Contributing

1. Fork repository
2. Create branch: `git checkout -b feature/my-feature`
3. Make changes & test locally
4. Commit: `git commit -m "Add feature: X"`
5. Push: `git push origin feature/my-feature`
6. Open Pull Request

**Contribution areas:** Code, Infrastructure, Docs, Tests, AIOps, Observability

---

## 📄 License

MIT License

---

## 🔗 Resources

**Official Docs:**
- [AWS EKS](https://docs.aws.amazon.com/eks/)
- [Kubernetes](https://kubernetes.io/docs/)
- [Terraform](https://developer.hashicorp.com/terraform)
- [ArgoCD](https://argo-cd.readthedocs.io/)
- [Prometheus](https://prometheus.io/docs/)
- [Grafana](https://grafana.com/docs/)
- [AWS Bedrock](https://docs.aws.amazon.com/bedrock/)

---

## 🎓 What You'll Learn

✅ Microservices architecture & design patterns  
✅ Docker containerization & orchestration  
✅ Kubernetes deployments & scaling  
✅ Infrastructure-as-Code with Terraform  
✅ CI/CD automation & container registries  
✅ GitOps principles & ArgoCD workflows  
✅ Monitoring, metrics & observability  
✅ Incident detection & response  
✅ AI-assisted operations with Bedrock  
✅ Real production debugging  

---

**Built with ❤️ for DevOps engineers learning the full stack.**

**Happy building! 🚀**
