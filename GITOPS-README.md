# Health App – GitOps with Argo CD

A hands-on project demonstrating how to manage Kubernetes application deployments using **Git as the single source of truth** and **Argo CD** for continuous delivery.

![Health App GitOps architecture](gitops-architecture.png)

## What is GitOps?

GitOps is an approach to managing application deployments and infrastructure through version-controlled files stored in Git. The Git repository describes the **desired state** of the application. Argo CD continuously compares that desired state with the live Kubernetes cluster and can synchronize differences.

In this project:

- **GitHub** stores the Kubernetes manifests and desired configuration.
- **Argo CD** watches the repository and synchronizes the cluster.
- **Kubernetes (Minikube)** runs the frontend, backend, and MongoDB workloads.

## Architecture and workflow

1. A developer updates application code or Kubernetes manifests.
2. The changes are committed and pushed to GitHub.
3. Argo CD detects the repository change.
4. Argo CD synchronizes the desired state to Kubernetes.
5. Kubernetes creates or updates the application resources.

## Project components

| Component | Responsibility |
|---|---|
| Frontend | User interface |
| Backend | Application API and business logic |
| MongoDB | Application database |
| Docker | Builds and packages application images |
| Docker Hub | Stores container images |
| Minikube | Local Kubernetes cluster |
| Argo CD | GitOps continuous delivery |
| GitHub | Source control and desired-state repository |

## Repository structure

```text
health-app/
├── argocd/
│   └── application.yaml       # Argo CD Application definition
├── backend/                   # Backend source code and Dockerfile
├── frontend/                  # Frontend source code and Dockerfile
├── k8s.yaml                   # Kubernetes manifests
├── compose.yml                # Local Docker Compose setup
├── gitops-architecture.png    # GitOps architecture illustration
├── .gitignore
└── README.md
```

The structure above reflects the project layout. Add or rename files to match the actual contents of your repository.

## Example: Argo CD Application

The following is an example `argocd/application.yaml`. Replace the repository URL with your own GitHub repository URL and confirm that `path` points to the directory containing your Kubernetes manifests.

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

Apply the Application definition:

```bash
kubectl apply -f argocd/application.yaml
```

> Keep the Argo CD Application definition separate from the workload manifests it manages. In this layout, the Application points to the repository root (`path: .`), where `k8s.yaml` lives.

## Example: Kubernetes Deployment manifest

This is a simplified example of a frontend Deployment. Ensure the image name, container port, labels, and replica count match your actual application.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend
          image: sambitmass/health:frontend
          ports:
            - containerPort: 3000
```

## Deploy and verify

Start Minikube:

```bash
minikube start
```

Apply the manifests manually for an initial Kubernetes deployment, if needed:

```bash
kubectl apply -f k8s.yaml
```

Check the resources:

```bash
kubectl get nodes
kubectl get all
kubectl get pods
kubectl get services
kubectl get pvc
```

Open the frontend Service (use the actual Service type and port configured in your manifest):

```bash
minikube service frontend-service
```

Check the Argo CD Application:

```bash
kubectl get applications -n argocd
kubectl describe application health-app -n argocd
```

## GitOps features practiced

### 1. Automatic Sync

When a change is committed to the tracked Git branch, Argo CD can automatically apply the updated manifests to Kubernetes.

Example workflow:

```bash
# Edit k8s.yaml, then:
git add k8s.yaml
git commit -m "Update frontend configuration"
git push origin main
```

### 2. Self-Healing

Self-healing detects live-cluster drift and restores the desired state from Git when enabled.

A practice test:

```bash
kubectl delete deployment frontend
kubectl get applications -n argocd
kubectl get deployment frontend -w
```

Expected behavior: Argo CD detects that the Deployment is missing and recreates it from Git, provided automatic sync and self-heal are enabled and the Deployment still exists in the tracked Git path.

### 3. Pruning

Pruning removes resources managed by Argo CD when their manifests are removed from Git, provided pruning is enabled.

Safe practice:

1. Back up `k8s.yaml`.
2. Remove only a test resource manifest, such as `frontend-service`, from the tracked Git configuration.
3. Commit and push the change.
4. Watch the Argo CD Application and verify the resource is pruned.
5. Restore the manifest in Git and push again.

Do not remove database, storage, or production resources for this exercise.

## Kubernetes hands-on commands

Scale the frontend to three replicas:

```bash
kubectl scale deployment frontend --replicas=3
kubectl get deployment frontend
kubectl get pods
```

Scale it back to one replica:

```bash
kubectl scale deployment frontend --replicas=1
```

Inspect rollout status and history:

```bash
kubectl rollout status deployment/frontend
kubectl rollout history deployment/frontend
```

Inspect application resources and logs:

```bash
kubectl describe deployment frontend
kubectl logs deployment/frontend
kubectl get pods -w
```

**GitOps note:** If the replica count is declared in Git and Argo CD self-healing is enabled, a manual `kubectl scale` that differs from Git may be reverted. For a GitOps-managed change, update `replicas` in the manifest and push the commit.

## Benefits of GitOps

- **Version control:** Changes are recorded in Git history.
- **Repeatability:** The desired configuration can be applied consistently.
- **Visibility:** Pull requests and commits show who changed configuration and why.
- **Drift correction:** Argo CD can detect and correct differences between Git and the cluster.
- **Reduced manual work:** Deployments can be synchronized automatically.

## Security notes

- Do not commit real passwords, API keys, or database credentials to Git.
- Do not treat base64-encoded Kubernetes Secret data as encryption.
- Use a suitable secret-management solution for real environments.
- Use image tags that identify a specific build; consider immutable digests for stronger release traceability.
- Restrict Argo CD and Kubernetes access with appropriate RBAC.

## Future improvements

- Add a GitHub Actions CI workflow to build and push Docker images.
- Separate Kubernetes manifests into files or use Kustomize/Helm.
- Add readiness and liveness probes.
- Define CPU and memory requests and limits.
- Add Prometheus and Grafana monitoring.
- Introduce a secure secret-management workflow.

## Learning outcomes

This project provides practical experience with Docker image workflows, Kubernetes Deployments and Services, Minikube, Git-based desired state, Argo CD synchronization, self-healing, pruning, and scaling.

---

**Key idea:** Git describes what the cluster should run. Argo CD helps make the live Kubernetes cluster match that desired state.
