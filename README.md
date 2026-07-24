# Cloud Computing Project - Phase 2

## Overview

This project is the second phase of the Cloud Computing course project.

The goal of this phase is to migrate the Phase 1 application from a manually executed Docker-based environment into a cloud-native infrastructure using **Kubernetes**, **GitLab CI/CD**, and **Hadoop MapReduce**.

The system deploys multiple backend services behind an Nginx reverse proxy, generates workloads automatically, executes Hadoop Streaming jobs, and automates the entire workflow through GitLab pipelines.

---

# Project Architecture

```
                    GitLab
                       │
                       │
                GitLab Runner
                       │
                Kubernetes Cluster
                       │
     ┌─────────────────┴─────────────────┐
     │                                   │
 Backend Services                    Kubernetes Jobs
     │                                   │
     │                            Traffic Generator
     │                                   │
     │                            Hadoop MapReduce
     │                                   │
     └───────────────PVC─────────────────┘
                     │
             Logs / Outputs / Reports
```

---

# Technologies

- Docker
- Kubernetes
- Minikube
- kubectl
- Helm
- GitLab
- GitLab Runner
- Nginx
- Hadoop Streaming
- Python
- Bash

---

# Project Structure

```
phase2_code/
│
├── kubernetes/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── pvc.yaml
│   │
│   ├── backend/
│   │   ├── match-deployment.yaml
│   │   ├── match-service.yaml
│   │   ├── team-deployment.yaml
│   │   ├── team-service.yaml
│   │   ├── stadium-deployment.yaml
│   │   └── stadium-service.yaml
│   │
│   ├── nginx/
│   │   ├── nginx-configmap.yaml
│   │   ├── nginx-deployment.yaml
│   │   └── nginx-service.yaml
│   │
│   ├── jobs/
│   │   ├── traffic-generator-job.yaml
│   │   └── mapreduce-job.yaml
│   │
│   └── gitlab/
│       ├── gitlab-values.yaml
│       └── gitlab-runner-values.yaml
│
├── services/
│
├── traffic-generator/
│   ├── Dockerfile
│   ├── main.py
│   ├── requirements.txt
│   └── run.sh
│
├── mapreduce/
│   ├── Dockerfile
│   └── run_mapreduce.sh
│
├── reports/
│
├── .gitlab-ci.yml
│
└── README.md
```

---

# Kubernetes Components

The project uses the following Kubernetes resources.

## Namespace

- Isolates all project resources.

## Deployments

- Match Service
- Team Service
- Stadium Service
- Nginx Reverse Proxy

## Services

Each deployment is exposed through a Kubernetes Service.

## ConfigMap

Stores non-sensitive configuration.

Examples:

- Application settings
- Environment configuration
- Nginx configuration

## Secret

Stores sensitive information.

Examples:

- GitLab tokens
- Runner registration tokens
- Credentials

## PersistentVolumeClaim

Shared storage used for:

- Logs
- Hadoop outputs
- Reports
- Generated datasets

## Jobs

Two Kubernetes Jobs are used.

### Traffic Generator

Automatically generates HTTP traffic toward the Nginx service.

### Hadoop MapReduce

Runs all Hadoop Streaming jobs and stores the results on the persistent volume.

---

# Deployment Workflow

```
Docker Images
      │
      ▼
GitLab Pipeline
      │
      ▼
Build
      │
      ▼
Push Images
      │
      ▼
Deploy to Kubernetes
      │
      ▼
Traffic Generation
      │
      ▼
MapReduce Analysis
      │
      ▼
Reports
```

---

# GitLab CI/CD Pipeline

Pipeline stages

```
test

build

deploy

traffic

mapreduce

validate

report

publish
```

---

# Running the Project

## 1. Start Minikube

```bash
minikube start --driver=docker --cpus=4 --memory=8192
```

---

## 2. Create Namespace

```bash
kubectl apply -f kubernetes/namespace.yaml
```

---

## 3. Deploy Backend Services

```bash
kubectl apply -f kubernetes/backend/
```

---

## 4. Deploy Nginx

```bash
kubectl apply -f kubernetes/nginx/
```

---

## 5. Deploy Configurations

```bash
kubectl apply -f kubernetes/configmap.yaml

kubectl apply -f kubernetes/secret.yaml

kubectl apply -f kubernetes/pvc.yaml
```

---

## 6. Run Traffic Generator

```bash
kubectl apply -f kubernetes/jobs/traffic-generator-job.yaml
```

---

## 7. Run Hadoop MapReduce

```bash
kubectl apply -f kubernetes/jobs/mapreduce-job.yaml
```

---

# Monitoring

Check Nodes

```bash
kubectl get nodes
```

Pods

```bash
kubectl get pods -n cc-project
```

Services

```bash
kubectl get svc -n cc-project
```

Jobs

```bash
kubectl get jobs -n cc-project
```

PVC

```bash
kubectl get pvc -n cc-project
```

Logs

```bash
kubectl logs <pod-name>
```

---

# Expected Outputs

After successful execution, the project produces

- Running Kubernetes cluster
- Backend services
- Nginx reverse proxy
- Traffic generation logs
- Hadoop MapReduce outputs
- Persistent storage
- GitLab CI/CD pipeline
- Reports and generated artifacts

---

# Future Improvements

- Horizontal Pod Autoscaler
- Prometheus Monitoring
- Grafana Dashboard
- Ingress Controller
- HTTPS with Cert-Manager
- ArgoCD Continuous Delivery

---

# Author

Cloud Computing Course Project

Phase 2

Kubernetes • GitLab CI/CD • Hadoop Streaming