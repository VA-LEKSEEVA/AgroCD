# Module 10 - ArgoCD
## Установка ArgoCD через Helm

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
kubectl create namespace argocd
helm upgrade --install argocd argo/argo-cd -n argocd -f install/argocd-values.yaml
