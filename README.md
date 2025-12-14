# 🚀 Kubernetes Multi-Environment Infrastructure

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/helm-%230F1689.svg?style=for-the-badge&logo=helm&logoColor=white)
![ArgoCD](https://img.shields.io/badge/argocd-%23EF7B4D.svg?style=for-the-badge&logo=argo&logoColor=white)

> Production-ready Kubernetes infrastructure with GitOps workflow, multi-environment support, and best practices implementation.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Environments](#environments)
- [Deployment](#deployment)
- [Monitoring](#monitoring)
- [Security](#security)
- [Contributing](#contributing)

## 🎯 Overview

This project demonstrates a complete Kubernetes infrastructure setup supporting multiple environments (dev, staging, production) with GitOps practices, automated deployments, and comprehensive monitoring.

**Key Highlights:**
- ✅ Multi-cluster/namespace architecture
- ✅ GitOps with ArgoCD
- ✅ Automated CI/CD pipelines
- ✅ Infrastructure as Code (IaC)
- ✅ Built-in monitoring and logging
- ✅ Security best practices (RBAC, Network Policies, Pod Security Standards)

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    GitOps Repository                     │
│                      (This Repo)                         │
└─────────────┬───────────────────────────────────────────┘
              │
              │ ArgoCD Sync
              │
    ┌─────────┴─────────┬──────────────┬─────────────┐
    │                   │              │             │
┌───▼────┐      ┌──────▼─────┐  ┌─────▼────┐  ┌────▼─────┐
│  Dev   │      │  Staging   │  │   Prod   │  │ Tooling  │
│  NS    │      │     NS     │  │    NS    │  │    NS    │
└────────┘      └────────────┘  └──────────┘  └──────────┘
```

## ✨ Features

### Infrastructure Components

- **Ingress Controller**: NGINX Ingress with SSL/TLS termination
- **Service Mesh**: Istio for advanced traffic management
- **Certificate Management**: cert-manager for automated SSL certificates
- **Secret Management**: Sealed Secrets for encrypted secret storage
- **Storage**: Dynamic provisioning with CSI drivers
- **Autoscaling**: HPA and VPA configured

### Monitoring & Observability

- **Metrics**: Prometheus + Grafana dashboards
- **Logging**: EFK Stack (Elasticsearch, Fluentd, Kibana)
- **Tracing**: Jaeger for distributed tracing
- **Alerts**: AlertManager with Slack/PagerDuty integration

### Security Features

- RBAC policies for all environments
- Network Policies for traffic isolation
- Pod Security Standards enforcement
- Regular vulnerability scanning with Trivy
- Secret encryption at rest

## 🔧 Prerequisites

Before you begin, ensure you have:

- Kubernetes cluster (v1.25+)
- kubectl (v1.25+)
- Helm (v3.10+)
- ArgoCD CLI (optional)
- Docker (for local development)

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/k8s-multi-env.git
cd k8s-multi-env
```

### 2. Install ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 3. Deploy infrastructure

```bash
# Apply base infrastructure
kubectl apply -k infrastructure/base/

# Deploy to dev environment
kubectl apply -k environments/dev/

# Access ArgoCD UI
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

### 4. Get ArgoCD admin password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

## 📁 Project Structure

```
k8s-multi-env/
├── applications/               # Application manifests
│   ├── backend/
│   ├── frontend/
│   └── database/
├── infrastructure/            # Infrastructure components
│   ├── base/
│   │   ├── ingress-nginx/
│   │   ├── cert-manager/
│   │   └── sealed-secrets/
│   └── monitoring/
│       ├── prometheus/
│       ├── grafana/
│       └── alertmanager/
├── environments/              # Environment-specific configs
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   └── values.yaml
│   ├── staging/
│   └── production/
├── argocd/                   # ArgoCD application definitions
│   ├── apps/
│   └── projects/
├── scripts/                  # Utility scripts
│   ├── bootstrap.sh
│   └── cleanup.sh
└── docs/                     # Documentation
    ├── architecture.md
    └── runbooks/
```

## 🌍 Environments

### Development
- **Namespace**: `development`
- **Replicas**: 1
- **Resources**: Minimal
- **Auto-deploy**: Enabled on every commit

### Staging
- **Namespace**: `staging`
- **Replicas**: 2
- **Resources**: Medium
- **Auto-deploy**: Enabled on tags

### Production
- **Namespace**: `production`
- **Replicas**: 3+ with HPA
- **Resources**: High availability
- **Auto-deploy**: Manual approval required

## 🔄 Deployment

### GitOps Workflow

1. **Commit** changes to feature branch
2. **PR Review** and approval
3. **Merge** to main
4. **ArgoCD** auto-syncs to dev
5. **Tag release** for staging/production
6. **Manual approval** for production

### Manual Deployment

```bash
# Deploy specific app to environment
kubectl apply -k environments/dev/apps/backend/

# Rollback deployment
kubectl rollout undo deployment/backend -n development

# Check deployment status
kubectl rollout status deployment/backend -n development
```

## 📊 Monitoring

Access monitoring dashboards:

```bash
# Grafana
kubectl port-forward svc/grafana -n monitoring 3000:3000

# Prometheus
kubectl port-forward svc/prometheus -n monitoring 9090:9090

# Kibana
kubectl port-forward svc/kibana -n logging 5601:5601
```

**Pre-configured Dashboards:**
- Cluster Overview
- Node Metrics
- Pod Resources
- Application Performance
- Network Traffic

## 🔐 Security

### RBAC Configuration

```bash
# Create service account
kubectl create serviceaccount dev-user -n development

# Apply RBAC policies
kubectl apply -f infrastructure/rbac/dev-role.yaml
```

### Network Policies

All namespaces have default-deny network policies. Whitelist rules are defined per application.

### Secrets Management

```bash
# Seal a secret
kubeseal --format yaml < secret.yaml > sealed-secret.yaml

# Apply sealed secret
kubectl apply -f sealed-secret.yaml
```

## 🛠️ Troubleshooting

### Common Issues

**ArgoCD not syncing:**
```bash
# Force sync
argocd app sync <app-name> --force
```

**Pod crashes:**
```bash
# Check logs
kubectl logs -f pod/<pod-name> -n <namespace>

# Describe pod
kubectl describe pod/<pod-name> -n <namespace>
```

**Resource constraints:**
```bash
# Check node resources
kubectl top nodes

# Check pod resources
kubectl top pods -n <namespace>
```

## 📚 Documentation

- [Architecture Deep Dive](./docs/architecture.md)
- [Runbooks](./docs/runbooks/)
- [Disaster Recovery](./docs/disaster-recovery.md)
- [Performance Tuning](./docs/performance.md)

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📝 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Kubernetes community
- ArgoCD team
- CNCF projects

## 📧 Contact

**Elias** - DevOps Engineer
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)

---

⭐ **If you find this project useful, please consider giving it a star!** ⭐
