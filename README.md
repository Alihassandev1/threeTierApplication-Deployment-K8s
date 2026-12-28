# Three-Tier E-commerce Application on Kubernetes

A hands-on Kubernetes project for deploying a small e-commerce-style application as separate frontend, backend, and PostgreSQL components. The manifests are designed for a local multi-node **KIND** cluster and demonstrate core Kubernetes workload, configuration, storage, networking, and resource-management concepts.

> Learning project: use it to practise Kubernetes fundamentals. Review the configuration and security notes below before deploying; the checked-in manifests are not a production-ready baseline.

## Architecture

```text
Browser
   |
   v
frontend-service (ClusterIP :80)
   |
   v
Frontend DaemonSet
   |
   v
backend-service (ClusterIP :8000)
   |
   v
Backend Deployment
   |  init step waits for PostgreSQL
   |  shared log volume / log-shipping pattern
   v
db-service (ClusterIP :5432)
   |
   v
PostgreSQL StatefulSet
   |
   v
PersistentVolumeClaim
```

All application resources are placed in the `ecommerce` namespace.

## What this project covers

| Area | Implementation |
|---|---|
| Local cluster | KIND configuration with one control-plane node and three worker nodes |
| Isolation | Dedicated `ecommerce` namespace |
| Configuration | ConfigMap for non-sensitive application settings |
| Credentials | Kubernetes Secret references for database credentials |
| Database | PostgreSQL StatefulSet with persistent storage |
| Storage | PersistentVolumeClaims for database data and an additional dump volume claim |
| Application workloads | Backend Deployment and frontend DaemonSet |
| Networking | ClusterIP Services for the database, backend, and frontend |
| Resource governance | LimitRange defaults and a namespace ResourceQuota |
| Container patterns | Backend startup wait for PostgreSQL and a shared-log pattern |
| Health checks | Frontend readiness and liveness HTTP probes |

## Repository layout

```text
.
├── docs/
│   └── K8S-Minikube-Local-Project.pdf
├── manifests/
│   ├── 00-config.yml
│   ├── 01-namespace.yml
│   ├── 02-configMap.yml
│   ├── 03-credentials.yml
│   ├── 04-limitRange.yml
│   ├── 05-resourceQuota.yml
│   ├── 06-dbDeployment.yml
│   ├── 07-persistanceVolumeClaim.yml
│   ├── 08-backend-deployment.yml
│   └── 09-frontend-deployment.yml
└── screenshots/
```

## Before deploying

1. **Replace the sample database credentials.** The checked-in `manifests/03-credentials.yml` contains Base64-encoded sample values. Base64 is encoding, not encryption. Do not reuse those values or commit real credentials.
2. **Align the PostgreSQL database name.** In `manifests/06-dbDeployment.yml`, `POSTGRES_DB` currently reads the `DB_HOST` key from the ConfigMap, while the backend connection string in the Secret names a different database. Make the database name used by PostgreSQL match the database name in `DATABASE_URL` before starting with a fresh database volume.
3. **Confirm the container images are available.** The backend and frontend manifests reference images in GitHub Container Registry. Build and publish the expected images, or change the image references to images you control.

For a disposable local lab, create the Secret directly in the cluster instead of applying the checked-in credentials manifest. Supply your own values:

```bash
kubectl create secret generic db-credentials -n ecommerce \
  --from-literal=DB_USERNAME='<database-user>' \
  --from-literal=DB_PASSWORD='<database-password>' \
  --from-literal=DATABASE_URL='postgresql://<database-user>:<database-password>@db-service:5432/<database-name>'
```

Keep real credentials out of source control. For production workloads, use an appropriate secret-management integration and review Kubernetes Secret encryption and access controls.

## Run locally with KIND

### Prerequisites

- Docker
- KIND
- kubectl
- Backend and frontend container images pushed to a registry reachable by the cluster

### 1. Create the cluster

The cluster configuration is in `manifests/00-config.yml`:

```bash
kind create cluster --name ecommerce --config manifests/00-config.yml
kubectl cluster-info --context kind-ecommerce
kubectl get nodes
```

### 2. Create the namespace and application configuration

```bash
kubectl apply -f manifests/01-namespace.yml
kubectl apply -f manifests/02-configMap.yml
```

Create the `db-credentials` Secret using your own values as shown in **Before deploying**. Do not apply the sample credentials file for real environments.

### 3. Apply resource policies and storage

```bash
kubectl apply -f manifests/04-limitRange.yml
kubectl apply -f manifests/05-resourceQuota.yml
kubectl apply -f manifests/07-persistanceVolumeClaim.yml
```

### 4. Deploy the database and application

After checking the database-name and image settings:

```bash
kubectl apply -f manifests/06-dbDeployment.yml
kubectl apply -f manifests/08-backend-deployment.yml
kubectl apply -f manifests/09-frontend-deployment.yml
```

### 5. Inspect the workloads

```bash
kubectl get pods,services,pvc -n ecommerce
kubectl get statefulsets,deployments,daemonsets -n ecommerce
kubectl describe pod -n ecommerce <pod-name>
kubectl logs -n ecommerce deployment/backend-deployment
```

To access the frontend locally:

```bash
kubectl port-forward -n ecommerce service/frontend-service 8080:80
```

Then open `http://localhost:8080`.

## Cleanup

Delete the local cluster when finished:

```bash
kind delete cluster --name ecommerce
```

This removes the KIND cluster and its local resources.

## Further improvements

- Move credentials to an external secret-management workflow.
- Fix and validate the PostgreSQL database-name configuration before a clean deployment.
- Add resource requests and limits consistently to every workload.
- Add backend readiness and liveness probes.
- Add Ingress or another deliberate external-access pattern.
- Add autoscaling and observability as the application evolves.

## Author

**Ali Hassan** · [GitHub](https://github.com/alihassandev1) · [LinkedIn](https://www.linkedin.com/in/alihassanmg1/)
