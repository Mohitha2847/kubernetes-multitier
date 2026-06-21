# Kubernetes Multi-Tier Application

## About

This project demonstrates a simple multi-tier application deployed on Kubernetes.

I used:

- Nginx as the frontend
- MySQL as the backend database
- Persistent Volume (PV) for storage
- Persistent Volume Claim (PVC) to request storage

This project was created to understand Kubernetes Deployments, Services and Persistent Volumes.

---

## Files Included

- pv.yaml
- pvc.yaml
- mysql-deployment.yaml
- mysql-service.yaml
- nginx-deployment.yaml
- nginx-service.yaml
- README.md

The screenshots of outputs are available in the `assets` folder.

---

## Resources Created

### Persistent Volume

Created a Persistent Volume of 1Gi for MySQL storage.

File:

`pv.yaml`

---

### Persistent Volume Claim

Created a Persistent Volume Claim to request storage from the Persistent Volume.

File:

`pvc.yaml`

---

### MySQL Deployment

Created a MySQL deployment with:

- MySQL 8 image
- Root password
- Persistent storage attached

File:

`mysql-deployment.yaml`

---

### MySQL Service

Created a ClusterIP service to expose MySQL inside the cluster.

File:

`mysql-service.yaml`

---

### Nginx Deployment

Created an Nginx deployment as the frontend application.

File:

`nginx-deployment.yaml`

---

### Nginx Service

Created a ClusterIP service to expose Nginx inside the cluster.

File:

`nginx-service.yaml`

---

## Commands Used

Apply all resources:

```bash
kubectl apply -f pv.yaml

kubectl apply -f pvc.yaml

kubectl apply -f mysql-deployment.yaml

kubectl apply -f mysql-service.yaml

kubectl apply -f nginx-deployment.yaml

kubectl apply -f nginx-service.yaml