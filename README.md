# Health Platform

A full-stack hospital management system with role-based dashboards for patients, doctors, ambulance drivers, and admins — including live ambulance tracking, appointment scheduling, medical records, and prescription management.

## Tech Stack

**Backend:** Node.js, Express, MongoDB (Mongoose), Socket.IO, JWT auth, Cloudinary (uploads), Nodemailer
**Frontend:** React, Vite, Socket.IO client
**Infra:** Docker, deployed on Vercel (frontend)

## Features

- **Auth** — email/password registration and login, Google Sign-In, email verification, password reset
- **Role-based dashboards** — Admin, Doctor, Patient, Ambulance Driver
- **Appointments & medical records** — booking, prescriptions, patient history
- **Live ambulance tracking** — real-time location updates and dispatch notifications via Socket.IO
- **Admin verification** — doctors and ambulance drivers require admin approval before login

## Project Structure

```
backend/
  config/        # Cloudinary, DB connection
  controllers/    # Route handlers (admin, ambulance, auth, doctor, patient)
  middleware/     # Auth guard, error handler, file upload
  models/         # Mongoose schemas
  routes/         # Express routers
  utils/          # Token/ID generation, email sending, admin seeding
  server.js       # App entry point
  socket.js       # Socket.IO setup

frontend/
  src/
    api/          # API client
    components/   # Shared UI components
    context/      # Auth & theme context providers
    lib/          # Socket client
    pages/        # Route-level pages/dashboards
    utils/        # Geo & prescription helpers
```

## Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)
- Docker & Docker Compose (optional, for containerized setup)

## Environment Variables

Create a `.env` file in `backend/` with:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

# Google Sign-In (optional)
GOOGLE_CLIENT_ID=

# Cloudinary (for avatar/file uploads)
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Frontend URL (used in email links)
CLIENT_URL=http://localhost:5173

# SMTP (optional — if omitted, emails are logged to the console instead of sent)
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
SMTP_FROM=

# Admin seed credentials (used by utils/seedAdmin.js)
ADMIN_NAME=
ADMIN_EMAIL=
ADMIN_PASSWORD=
```

> **Note:** SMTP is optional. If `SMTP_HOST`, `SMTP_USER`, or `SMTP_PASS` are not set, `sendEmail.js` automatically falls back to logging verification/reset links to the console instead of sending real emails — useful for local development.

Create a `.env` file in `frontend/` with:

```env
VITE_API_URL=http://localhost:5000
VITE_GOOGLE_CLIENT_ID=
```

## Getting Started (Local)

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend (in a separate terminal)
cd frontend
npm install
npm run dev
```

Backend runs on `http://localhost:5000`, frontend on `http://localhost:5173` by default.

### Seed the admin account

```bash
node utils/seedAdmin.js
```

## Getting Started (Docker)

```bash
docker compose up --build
```

To seed the admin account inside the running backend container:

```bash
docker exec -it <backend-container-name> node utils/seedAdmin.js
```

> Use `docker ps` to confirm the exact container name if it differs from `backend`.

## Getting Started (Kubernetes)

Manifests live in `k8s/` (or wherever you place `deployment.yaml`) and define:

- **`backend-config`** (ConfigMap) — non-sensitive backend env vars (`MONGO_URL`, `PORT`, `CLIENT_URL`, `SMTP_*`, `ADMIN_*`, `JWT_EXPIRES_IN`, `GOOGLE_CLIENT_ID`)
- **`backend-secret`** (Secret) — sensitive values (`JWT_SECRET`, `CLOUDINARY_*`)
- **`mongo`** — MongoDB Deployment + PVC (1Gi) + ClusterIP Service on `27017`
- **`backend`** — Deployment + NodePort Service (`30001` → container `5000`), loads env via `envFrom` (ConfigMap + Secret)
- **`frontend`** — Deployment + NodePort Service (`30003` → container `5173`), points at the backend via `VITE_API_URL`

> ⚠️ **Before committing:** the sample manifest contains real-looking secrets (Google Client ID, JWT secret, Cloudinary credentials). Rotate any credentials that were shared outside a secure channel, and keep `backend-secret` out of version control — use `kubectl create secret` directly, a sealed-secrets/external-secrets controller, or a `.gitignore`'d overlay instead of a plaintext `Secret` manifest.

### Deploy (Minikube example)

```bash
# Build images so Minikube's Docker daemon can see them
eval $(minikube docker-env)
docker build -t health-backend:latest ./backend
docker build -t health-frontend:latest ./frontend

# Apply manifests
kubectl apply -f deployment.yaml

# Check pods/services
kubectl get pods
kubectl get svc

# Get Minikube's IP (used in CLIENT_URL / VITE_API_URL, e.g. 192.168.49.2)
minikube ip
```

Once running:

- Backend: `http://<minikube-ip>:30001`
- Frontend: `http://<minikube-ip>:30003`

### Seed the admin account (Kubernetes)

```bash
kubectl exec -it deploy/backend -- node utils/seedAdmin.js
```

### Notes

- `CLIENT_URL` and `VITE_API_URL` are pinned to the Minikube node IP + NodePort in this setup — update both if the IP changes (e.g. after `minikube delete && minikube start`) or when moving to a real ingress/LoadBalancer setup.
- MongoDB data persists via the `mongo-pvc` PersistentVolumeClaim (1Gi, `ReadWriteOnce`) — it survives pod restarts but is tied to the underlying node/storage class.
- For production, replace NodePort services with an Ingress + TLS, and swap the plaintext `backend-secret` for a proper secrets manager.

## API Overview

| Route prefix     | Purpose                                  |
|-------------------|-------------------------------------------|
| `/api/auth`       | Registration, login, Google auth, password reset, email verification |
| `/api/patient`    | Patient profile, appointments, records    |
| `/api/doctor`     | Doctor profile, availability, prescriptions |
| `/api/ambulance`  | Ambulance requests, live location updates |
| `/api/admin`      | User management, doctor/driver verification |

## License

_Add your license here._
