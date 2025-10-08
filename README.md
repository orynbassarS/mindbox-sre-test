#  Mindbox SRE Test — Kubernetes Deployment with KEDA

This repository contains a **Kubernetes deployment design** for a fictional Mindbox web application.  
The goal was to build a **highly available**, **resource-efficient**, and **automatically scalable** system that adapts to daily traffic cycles.

---

##  Architecture Overview

**Main Components**
| Component | Description |
|------------|-------------|
| **Deployment** | Runs `nginx` as the sample web app, simulating 5–10s initialization time with probes and graceful shutdown. |
| **Service** | Internal `ClusterIP` for traffic routing inside the cluster. |
| **PodDisruptionBudget** | Ensures at least 2 pods stay up during node maintenance. |
| **KEDA ScaledObject** | Provides **cron-based autoscaling** (day/night scaling). |
| **ConfigMap** | Contains architecture notes and rationale for reviewers. |

---

## ️ Scaling Logic

| Time (Moscow TZ) | Desired Replicas | Reason |
|------------------|------------------|--------|
|  07:00 – 02:00 | 3 | Daytime peak load |
|  02:00 – 07:00 | 1 | Nighttime low traffic |

KEDA automatically changes the replica count based on this schedule.  
CPU & memory requests/limits also ensure **low baseline costs** with enough burst capacity.

---

##  Deployment Steps

>  Tested on macOS + minikube with Docker driver

### Start Kubernetes (minikube)
```bash
minikube start --cpus=2 --memory=3500

## Install KEDA
kubectl apply -f https://github.com/kedacore/keda/releases/download/v2.15.0/keda-2.15.0.yaml
kubectl get pods -n keda -w

Wait until:
keda-operator              1/1   Running
keda-metrics-apiserver     1/1   Running
keda-admission             1/1   Running

## Deploy Mindbox App
kubectl apply -f manifests/deployment.yaml
kubectl get all -n mindbox-app

## Verify Scaling
kubectl get scaledobject -n mindbox-app
kubectl describe scaledobject mindbox-schedule-scaler -n mindbox-app

## Verification Output
$ kubectl get all -n mindbox-app
NAME                                       READY   STATUS    RESTARTS   AGE
pod/mindbox-deployment-859c7cd6dc-slgm1   1/1     Running   0          18m
pod/mindbox-deployment-859c7cd6dc-thb24   1/1     Running   0          18m

NAME                  TYPE        CLUSTER-IP      PORT(S)   AGE
service/mindbox-svc   ClusterIP   10.101.120.8    80/TCP    115m

$ kubectl get scaledobject -n mindbox-app
NAME                      READY   ACTIVE   TRIGGERS
mindbox-schedule-scaler   True    True     cron

## Repository Structure
mindbox-sre-test/
├── manifests/
│   └── deployment.yaml   # All Kubernetes manifests (Namespace, Deployment, Service, KEDA, etc.)
└── README.md             # Explanation and setup guide

## Design Highlights
• Graceful startup & shutdown — probes and preStop lifecycle simulate real-world app behavior.
• Resource-efficient — low CPU/memory requests to minimize cluster cost.
• Fault-tolerant — PDB ensures at least 2 pods remain during node maintenance.
• Smart scaling — KEDA handles time-based (cron) scaling declaratively.

## Summary
This project demonstrates:
• Best practices for SRE-oriented Kubernetes design.
• Time-based scaling with KEDA.
• Proper usage of probes, lifecycle hooks, and resource requests/limits.
• Clean YAML structure suitable for production-ready clusters.

Author: Orynbassar Spabek
Role: Site Reliability Engineer (SRE) — Mindbox Test Project
Date: October 2025
