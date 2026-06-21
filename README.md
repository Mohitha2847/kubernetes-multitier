# Kubernetes Multi-Tier Application

## Overview

This project demonstrates the deployment of a simple multi-tier application on Kubernetes.

The application consists of:

- Nginx as the front-end web server
- MySQL as the back-end database
- Persistent Volume (PV) for storage
- Persistent Volume Claim (PVC) for requesting storage

---

## Architecture

```
          +----------------+
          |     Nginx      |
          |   Front-end    |
          +--------+-------+
                   |
             ClusterIP Service
                   |
          +--------v-------+
          |     MySQL      |
          |    Database    |
          +--------+-------+
                   |
                PVC
                   |
                  PV
```

---

## Project Structure

```
kubernetes-multitier

│
├── pv.yaml

├── pvc.yaml

├── mysql-deployment.yaml

├── mysql-service.yaml

├── nginx-deployment.yaml

├── nginx-service.yaml

├── README.md

└── assets
    ├── format.png
    ├── nginx-output.png
    └── get-all.png
```

---

## Kubernetes Resources

### Persistent Volume

The Persistent Volume provides storage for the MySQL database.

File:

```text
pv.yaml
```

---

### Persistent Volume Claim

The Persistent Volume Claim requests storage from the Persistent Volume.

File:

```text
pvc.yaml
```

---

### MySQL Deployment

The MySQL deployment creates a database pod and mounts persistent storage.

File:

```text
mysql-deployment.yaml
```

---

### MySQL Service

The MySQL Service exposes the database within the cluster.

File:

```text
mysql-service.yaml
```

---

### Nginx Deployment

The Nginx deployment creates the front-end web server.

File:

```text
nginx-deployment.yaml
```

---

### Nginx Service

The Nginx Service exposes the front-end application within the cluster.

File:

```text
nginx-service.yaml
```

---

## Commands Used

### Apply Resources

```bash
kubectl apply -f pv.yaml

kubectl apply -f pvc.yaml

kubectl apply -f mysql-deployment.yaml

kubectl apply -f mysql-service.yaml

kubectl apply -f nginx-deployment.yaml

kubectl apply -f nginx-service.yaml
```

### Verify Deployments

```bash
kubectl get deployments
```

### Verify Pods

```bash
kubectl get pods
```

### Verify Services

```bash
kubectl get services
```

### Verify Persistent Volume

```bash
kubectl get pv
```

### Verify Persistent Volume Claim

```bash
kubectl get pvc
```

### View All Resources

```bash
kubectl get all
```

---

## Verification

The Kubernetes control plane was successfully started using Docker Desktop.

All Kubernetes resources were created successfully.

The deployments created running pods.

Services exposed the front-end and database inside the cluster.

Persistent Volume and Persistent Volume Claim were successfully bound and used by MySQL.

---

## Concepts Learned

- Kubernetes Deployments
- Kubernetes Services
- Persistent Volumes
- Persistent Volume Claims
- Multi-tier Architecture
- Internal Cluster Networking
- Resource Management using kubectl

---
## Application Output

The Nginx frontend was successfully deployed and accessed from the local machine using Kubernetes port forwarding.

Command used:

```bash
kubectl port-forward service/nginx-service 8080:80
```

The application was accessed at:

```text
http://localhost:8080
```

The default Nginx webpage was displayed successfully, confirming that:

- The Nginx Deployment was running correctly.
- The Nginx Service exposed the application inside the cluster.
- Kubernetes networking was functioning properly.
- The multi-tier application was deployed successfully.

A screenshot of the running webpage is included in the `assets` folder.

## Outcome

Successfully deployed a multi-tier application using Kubernetes with Nginx, MySQL, Persistent Volumes, and Services.