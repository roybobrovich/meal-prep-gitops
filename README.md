# 🚀 Meal Prep Calculator - GitOps Repository

This repository contains ArgoCD Application definitions for deploying the Meal Prep Calculator to Kubernetes.

## 📁 Structure
```
meal-prep-gitops/
├── apps/                    # ArgoCD Application definitions
│   ├── backend.yaml        # Backend service
│   ├── frontend.yaml       # Frontend service
│   └── database.yaml       # PostgreSQL database
└── environments/           # Environment-specific configs
    └── minikube/          # Local development
```

## 🎯 GitOps Workflow

1. **Application code** is in: `meal-prep-app` repository
2. **Helm charts** are in: `meal-prep-app/helm/`
3. **ArgoCD Applications** are in: THIS repository
4. **ArgoCD watches** this repo and auto-deploys changes

## 🔄 How It Works
```
Developer pushes to meal-prep-app
         ↓
GitHub Actions builds Docker images
         ↓
Images pushed to Docker Hub
         ↓
Update image tags in meal-prep-app
         ↓
ArgoCD detects changes
         ↓
ArgoCD syncs to Kubernetes
         ↓
Application updated automatically! 🎉
```

## 📝 Usage

To deploy all applications:
```bash
# Apply all applications to ArgoCD
kubectl apply -f apps/
```

ArgoCD will then automatically:
- Pull Helm charts from meal-prep-app repo
- Deploy to Kubernetes
- Keep everything in sync
- Self-heal if manual changes are made

## 🎓 Benefits of GitOps

✅ **Git as Single Source of Truth**
✅ **Automatic Deployment**
✅ **Version Control for Infrastructure**
✅ **Easy Rollbacks**
✅ **Audit Trail**
✅ **Self-Healing**
