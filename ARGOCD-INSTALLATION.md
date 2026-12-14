# Install and Configure Argo CD on Kubernetes

This guide explains how to install Argo CD on a Kubernetes cluster using Minikube and connect it to a GitHub repository for GitOps deployment.

## 1. Start Minikube

```bash
minikube start
```

Verify the cluster:

```bash
kubectl get nodes
```

## 2. Create Argo CD Namespace

```bash
kubectl create namespace argocd
```

## 3. Install Argo CD

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## 4. Verify Argo CD Installation

```bash
kubectl get pods -n argocd
kubectl get services -n argocd
```

Wait until the Argo CD Pods show `Running` and `Ready`.

## 5. Access Argo CD Dashboard

In this project, Argo CD Server is exposed using a NodePort Service.

Check the Minikube IP:

```bash
minikube ip
```

Check the Argo CD Service:

```bash
kubectl get svc argocd-server -n argocd
```

The HTTPS NodePort in this setup is `30239`.

Open in your browser:

```text
https://<MINIKUBE-IP>:30239
```

Replace `<MINIKUBE-IP>` with the output of `minikube ip`.

Your browser may show a certificate warning because this is a local development setup.

## 6. Get Argo CD Admin Password

```bash
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d
```

Login credentials:

```text
Username: admin
Password: <output-from-previous-command>
```

Change the initial password after logging in.

## 7. Connect GitHub Repository

Create an Argo CD Application configuration file:

`argocd/application.yaml`

Example:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: health-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/USERNAME/REPOSITORY.git
    targetRevision: main
    path: .
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Replace the GitHub repository URL with your own.

## 8. Apply Argo CD Application

```bash
kubectl apply -f argocd/application.yaml
```

Check the application:

```bash
kubectl get applications -n argocd
```

## 9. Verify Deployment

```bash
kubectl get all
kubectl get pods
kubectl get services
```

Open the Argo CD dashboard and select `health-app` to monitor the deployment.

## 10. GitOps Features

The following features are configured and practiced:

- **Automatic Sync:** Automatically applies changes from Git.
- **Self-Healing:** Restores resources when live Kubernetes state differs from Git.
- **Pruning:** Deletes managed resources removed from Git.
- **Health Monitoring:** Displays application health and synchronization status.

## Useful Commands

```bash
kubectl get pods -n argocd
kubectl get svc -n argocd
kubectl get applications -n argocd
kubectl describe application health-app -n argocd
kubectl get all
```

## Project Result

Successfully installed Argo CD on Minikube, connected it to a GitHub repository, and deployed the Health App using GitOps.

**GitHub → Argo CD → Kubernetes → Health App**
