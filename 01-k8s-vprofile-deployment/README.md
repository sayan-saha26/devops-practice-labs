# Containerized vProfile Stack on Kubernetes

Multi-tier Java web application (`vprofile`) containerized with custom Docker images hosted on Docker Hub and deployed on an AWS Kubernetes cluster with Ingress, HTTPS/TLS, PersistentVolumeClaims, Secrets, and internal CoreDNS service discovery.

## Repository Structure

```text
├── Docker-files/          # Dockerfiles for app (Tomcat), db (MySQL), and web tiers
├── docker-compose.yml     # Local multi-container orchestration
├── kubedefs/              # Kubernetes Deployment, Service, Secret, PVC, and Ingress manifests
└── src/                   # Application source code and SQL dump

```

## Architecture & Traffic Flow

```mermaid
flowchart TD
    User([External User - HTTPS / Custom Domain]) --> ALB[AWS Application Load Balancer]
    ALB --> Ingress[Kubernetes Ingress]
    Ingress --> TomcatSvc[TomcatService - ClusterIP]
    TomcatSvc --> TomcatPod[Tomcat Deployment Pods]

    TomcatPod -- CoreDNS Lookup --> RMQSvc[RMQService - ClusterIP]
    TomcatPod -- CoreDNS Lookup --> MCSvc[MCService - ClusterIP]
    TomcatPod -- CoreDNS Lookup --> DBSvc[DBService - ClusterIP]

    RMQSvc --> RMQPod[RabbitMQ Deployment]
    MCSvc --> MCPod[Memcached Deployment]
    DBSvc --> DBPod[MySQL Deployment]

    Secret[(Kubernetes Secret)] -.-> RMQPod
    Secret -.-> DBPod
    DBPod --> PVC[PersistentVolumeClaim]
    PVC --> EBS[(AWS EBS Volume)]

```
---
## Tech Stack & Components
- **Container Registry:** Custom Docker images built and pushed to Docker Hub
- **Web / App Tier:** Apache Tomcat (vprofile WAR)
- **Database Tier:** MySQL 8 (initialized with src/main/resources/db_backup.sql)
- **Caching & Messaging:** Memcached & RabbitMQ
- **Orchestration:** Kubernetes (Deployments, ClusterIP Services, Ingress, Secrets, PVC/StorageClass)

### Prerequisites
- Docker & Docker Compose (for local multi-container testing)
- Kubernetes cluster (AWS EKS or kOps) with kubectl configured (see [kops Cluster Setup Guide](./kops-setup.md)) with `kubectl` configured
- Ingress Controller (e.g., NGINX Ingress Controller or AWS Load Balancer Controller)

## Deployment Steps
### 1. Run Locally with Docker Compose
```bash
docker compose build
docker images
docker compose up -d
docker ps
```
### 2. Create K8s Cluster on AWS and Check nodes
```bash
kubectl get nodes
```
### 3. Create NGINX Ingress Controller
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.3/deploy/static/provider/aws/deploy.yaml
```
### 4. Deploy on Kubernetes Manifests in Kubernetes Cluster
```bash
kubectl apply -f kubedefs/
```
### 5. Verify Pods, Services, deployment, and Ingress:
```bash
kubectl get pods
kubectl get svc
kubectl get deploy
kubectl get ingress
```
### 6. Configure DNS & Access Application
- Map the external AWS Load Balancer endpoint (from kubectl get svc -n ingress-nginx) to your custom domain in Route 53 / your DNS provider.
- Open your browser and navigate to your domain over HTTP/HTTPS.

## Cleanup
### 1. Delete Ingress Controller
```bash
kubectl delete -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.3/deploy/static/provider/aws/deploy.yaml
```
### 2. Delete all kubernetes Manifest
```bash
kubectl delete -f kubedefs/
```
### 3. Delete Kubernetes Cluster