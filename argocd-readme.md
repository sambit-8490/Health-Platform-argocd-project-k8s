# Health App – DevOps & GitOps Project

A containerized Health Application deployed on Kubernetes using Docker, Minikube, and Argo CD. This project demonstrates containerization, Kubernetes orchestration, GitOps-based deployments, automatic synchronization, self-healing, pruning, and scaling.

## 🚀 Project Overview

This project contains three main application components:

- **Frontend:** User interface of the Health App.
- **Backend:** Application backend and API services.
- **MongoDB:** Database for application data.

The application is containerized using Docker and deployed on a local Kubernetes cluster using Minikube. Argo CD manages Kubernetes resources through a GitOps workflow.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Docker | Containerization |
| Docker Hub | Container image registry |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| kubectl | Kubernetes management |
| Argo CD | GitOps continuous delivery |
| Git & GitHub | Source code and configuration management |
| MongoDB | Database |

## 🏗️ Project Architecture

```text
                 Developer
                     |
                     v
                GitHub Repo
                     |
                     v
                  Argo CD
                     |
              GitOps Synchronization
                     |
                     v
              Kubernetes Cluster
                  (Minikube)
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Frontend   Backend    MongoDB
       Deployment Deployment Deployment
          |          |          |
        Pods       Pods       Pods
```

## 📁 Project Structure

```text
health-app/
│
├── argocd/
│   └── application.yaml
│
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│
├── k8s.yaml
│
├── compose.yml
│
├── .gitignore
│
└── README.md
```

**Folder and file descriptions:**

- `argocd/` – Contains Argo CD Application configuration.
- `backend/` – Backend application source code and Dockerfile.
- `frontend/` – Frontend application source code and Dockerfile.
- `k8s.yaml` – Kubernetes manifests for application resources, including Deployments, Services, ConfigMap, Secret, and PersistentVolumeClaim.
- `compose.yml` – Docker Compose configuration for local development.
- `.gitignore` – Files and folders excluded from Git.
- `README.md` – Project documentation.

*Note: The frontend and backend subfolders above show a typical structure. Adjust their internal file names to match your actual source code.*

## 🐳 Docker Image

Docker Hub repository:

`https://hub.docker.com/r/sambitmass/health`

Application images:

- Frontend: `sambitmass/health:frontend`
- Backend: `sambitmass/health:backend`

Pull images:

```bash
docker pull sambitmass/health:frontend
docker pull sambitmass/health:backend
```

## ☸️ Kubernetes Deployment

The application is deployed on Minikube.

### Start Minikube

```bash
minikube start
```

### Apply Kubernetes manifests

```bash
kubectl apply -f k8s.yaml
```

### Verify resources

```bash
kubectl get all
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get pvc
```

### Access the application

Check the frontend Service:

```bash
kubectl get svc frontend-service
minikube service frontend-service
```

## 🔄 Argo CD – GitOps Deployment

Argo CD is used to continuously monitor the GitHub repository and synchronize the Kubernetes cluster with the desired configuration stored in Git.

### Argo CD Application

Configuration file:

`argocd/application.yaml`

The Application points to the GitHub repository and monitors the Kubernetes manifests.

### GitOps Workflow

1. Developer changes application code or Kubernetes YAML.
2. Changes are committed and pushed to GitHub.
3. Argo CD detects changes in the repository.
4. Argo CD synchronizes the desired state with Kubernetes.
5. Kubernetes creates or updates the required resources.

### GitOps Features Practiced

**1. Automatic Sync**

Argo CD automatically applies changes detected in Git.

**2. Self-Healing**

When a managed Kubernetes resource is manually deleted or changed, Argo CD can restore the desired state from Git when self-healing is enabled.

**3. Pruning**

When a managed resource is removed from Git, Argo CD can delete the corresponding Kubernetes resource when pruning is enabled.

**4. Health Monitoring**

Argo CD provides the health and synchronization status of application resources.

## 🧪 Hands-on Kubernetes Practice

The following operations were practiced as part of this project.

### 1. Kubernetes Scaling

Scale frontend replicas to three:

```bash
kubectl scale deployment frontend --replicas=3
```

Verify:

```bash
kubectl get pods
kubectl get deployments
```

Scale back to one:

```bash
kubectl scale deployment frontend --replicas=1
```

### 2. Self-Healing Test

Manually delete the frontend Deployment:

```bash
kubectl delete deployment frontend
```

Observe Argo CD detecting the difference and restoring the Deployment from Git when automatic self-healing is enabled.

### 3. Pruning Test

Remove a managed Kubernetes resource definition from Git, such as the frontend Service, and push the change.

With automatic sync and pruning enabled, Argo CD removes that resource from Kubernetes.

### 4. Deployment Rollout

Check rollout status:

```bash
kubectl rollout status deployment/frontend
```

View rollout history:

```bash
kubectl rollout history deployment/frontend
```

### 5. Pod Monitoring

```bash
kubectl get pods -w
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

## 🔍 Useful Kubernetes Commands

| Command | Description |
|---|---|
| `kubectl get all` | List common resources |
| `kubectl get pods` | List Pods |
| `kubectl get deployments` | List Deployments |
| `kubectl get services` | List Services |
| `kubectl describe pod <name>` | Inspect a Pod |
| `kubectl logs <name>` | View Pod logs |
| `kubectl get nodes` | List cluster nodes |
| `kubectl rollout status deployment/frontend` | Check rollout |
| `kubectl get pvc` | List PersistentVolumeClaims |

## 🎯 Learning Outcomes

Through this project, I gained practical experience with:

- Containerizing applications using Docker.
- Building and managing Docker images.
- Deploying multi-tier applications on Kubernetes.
- Managing Kubernetes Deployments, Services, ConfigMaps, Secrets, and PVCs.
- Using Minikube for local Kubernetes development.
- Implementing GitOps using Argo CD.
- Configuring Automatic Sync, Self-Healing, and Pruning.
- Performing Kubernetes scaling and rollout operations.
- Monitoring application resources and troubleshooting Pods.

## 🔮 Future Improvements

- Implement CI pipelines using GitHub Actions.
- Automate Docker image builds and pushes.
- Implement readiness and liveness probes.
- Configure CPU and memory requests and limits.
- Add Prometheus and Grafana monitoring.
- Improve Secret management.
- Organize Kubernetes manifests into separate files and environment overlays.

## 👨‍💻 Author

**DevOps Learning Project**

Built as a hands-on project to learn Docker, Kubernetes, and GitOps with Argo CD.

---

⭐ If you find this project useful, feel free to explore, fork, and improve it.
