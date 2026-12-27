<h1 align="center">SQL Report · MinIO Server</h1>

<p align="center">
  Private MinIO object storage for the SQL Report suite, deployable with Docker Compose or as plain Kubernetes manifests behind an internal-only NGINX Ingress.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MinIO-latest-C72E49?style=flat-square&logo=minio&logoColor=white" alt="MinIO">
  <img src="https://img.shields.io/badge/Kubernetes-manifests-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/ingress--nginx-internal-009639?style=flat-square&logo=nginx&logoColor=white" alt="ingress-nginx">
  <img src="https://img.shields.io/badge/Docker_Compose-v2-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose">
  <img src="https://img.shields.io/badge/status-superseded-lightgrey?style=flat-square" alt="Status: superseded">
</p>

> **Superseded:** this repository was continued as [storage-sql-report](https://github.com/luis122448/storage-sql-report),
> which shares this history and adds a MinIO setup script and bucket lifecycle rules. Use that repository for new deployments.

## About

This repository holds the object storage layer of the SQL Report suite. The
ingestor API ([api-sql-report](https://github.com/luis122448/api-sql-report), first developed as `data-ingestor-python`) writes its Parquet extracts to a `reports` bucket in
this MinIO instance and reads them back when a client asks for a report. MinIO is meant to be reachable only from
inside the cluster: the S3 API is published through a dedicated `nginx-internal` Ingress class whose controller has a
`ClusterIP` service and no external IP.

```mermaid
flowchart LR
    api[FastAPI ingestor<br/>api-sql-report] -->|S3 API :9000| ing[Ingress<br/>class nginx-internal]
    ing --> svc[Service<br/>ClusterIP]
    svc --> minio[MinIO<br/>minio-server]
    minio --> pvc[(PVC<br/>/data)]
    classDef current fill:#2563eb,stroke:#1e40af,color:#fff
    class minio current
```

## Features

- **Docker Compose** service for a single host: S3 API on `9000`, web console on `9001`, data bind-mounted from `/var/lib/minio`.
- **Kubernetes manifests** in `kubernetes/`: namespace `api-sql-reports`, Secret, PersistentVolumeClaim, Deployment, Service and Ingress.
- **Credentials from a Secret**: `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` are injected with `secretKeyRef`; the committed `secret.yaml` only holds placeholders.
- **Internal-only access** through a separate ingress-nginx controller installed with Helm (`nginx-internal` class, `ClusterIP` service).

## Tech stack

| Area | Technology |
|------|------------|
| Object storage | MinIO (`quay.io/minio/minio`) |
| Orchestration | Kubernetes (Deployment, Service, PVC, Secret, Ingress) |
| Ingress | ingress-nginx, installed with Helm as an internal-only class |
| Single host | Docker Compose |

## Getting started with Docker Compose

```bash
git clone https://github.com/luis122448/minio-server.git
cd minio-server
cat > .env <<'EOF'
MINIO_ROOT_USER=<minio-root-user>
MINIO_ROOT_PASSWORD=<minio-root-password>
EOF
sudo mkdir -p /var/lib/minio        # the compose volume is a bind mount to this path
docker compose up -d
```

The S3 API is then available on `http://localhost:9000` and the console on `http://localhost:9001`.

## Deploying on Kubernetes

**Prerequisites:** a cluster, `kubectl`, Helm, and a StorageClass for the PVC.

1. Install the internal ingress-nginx controller:

   ```bash
   helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
   helm repo update
   helm install ingress-nginx-internal ingress-nginx/ingress-nginx \
     --namespace ingress-nginx-internal --create-namespace \
     --set controller.service.type=ClusterIP \
     --set controller.ingressClassResource.name=nginx-internal \
     --set controller.ingressClassResource.controllerValue="k8s.io/ingress-nginx-internal" \
     --set controller.electionID=ingress-nginx-internal-leader \
     --set controller.ingressClassResource.default=false
   ```

2. Put base64-encoded credentials in `kubernetes/secret.yaml` (or create the Secret with `kubectl create secret`,
   which keeps them out of Git), set `storageClassName` in `pvc.yaml` and the host in `ingress.yaml`, then apply:

   ```bash
   kubectl apply -f kubernetes/namespace.yaml
   kubectl apply -f kubernetes/secret.yaml
   kubectl apply -f kubernetes/pvc.yaml
   kubectl apply -f kubernetes/deployment.yaml
   kubectl apply -f kubernetes/service.yml
   kubectl apply -f kubernetes/ingress.yaml
   ```

3. Open the console for debugging with a port-forward:

   ```bash
   kubectl get pods -n api-sql-reports
   kubectl port-forward -n api-sql-reports <minio-pod-name> 9001:9001   # then http://localhost:9001
   ```

Other pods reach the S3 API at the host defined in `ingress.yaml` (port 80, routed to MinIO's `9000`).

### Notes on the manifests

These are worth fixing before reuse:

- `ingress.yaml` points at a Service named `minio-service`, while `service.yml` creates `my-minio-service`.
- The Deployment runs 2 replicas against a single `ReadWriteOnce` PVC; MinIO in this mode should run 1 replica.
- `pvc.yaml` requests 1Gi from a cluster-specific StorageClass; change it to one available in your cluster.

## Configuration

| Variable | Where | Description |
|----------|-------|-------------|
| `MINIO_ROOT_USER` | `.env` / Secret `minio-secret` | MinIO root user (base64-encoded in the Secret) |
| `MINIO_ROOT_PASSWORD` | `.env` / Secret `minio-secret` | MinIO root password (base64-encoded in the Secret) |

## Related repositories

| Repository | Role | Stack |
|------------|------|-------|
| [storage-sql-report](https://github.com/luis122448/storage-sql-report) | Successor of this repository: MinIO storage of the SQL Report suite | MinIO · Kubernetes |
| [api-sql-report](https://github.com/luis122448/api-sql-report) | Scheduled Oracle extracts to Parquet, analytics API | FastAPI · pandas |
| [dashboard-sql-report](https://github.com/luis122448/dashboard-sql-report) | Web dashboard for the reports | Angular 18 · Chart.js |

## Author

**Luis Antonio Calvo Quispe** · BBG Software

- Portal: <https://bbg.pe>
- GitHub: [@luis122448](https://github.com/luis122448)
