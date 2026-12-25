# TaskHub — Kubernetes & DevOps Project

## Overview

TaskHub is a hands-on Kubernetes project built to practice and demonstrate core Kubernetes concepts in a local multi-node cluster using Kind (Kubernetes in Docker).

The project focuses on deploying and managing application workloads, configuring networking, persistent storage, resource management, and access control using Kubernetes YAML manifests.

## Technologies Used

* Kubernetes — Container orchestration
* Kind — Local multi-node Kubernetes cluster
* Docker — Container runtime
* kubectl — Kubernetes command-line tool
* NGINX — Frontend and backend demo workloads
* PostgreSQL — Database workload
* BusyBox — Jobs, CronJobs, and DaemonSet workloads
* YAML — Kubernetes resource configuration

## Cluster Architecture

The project runs on a local Kind cluster consisting of:

* 1 Control Plane node
* 2 Worker nodes

## Getting Started

Requires Docker, [kind](https://kind.sigs.k8s.io/) and kubectl.

```bash
# 1. Create the 3-node cluster
kind create cluster --config kind-config.yaml

# 2. Install the NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.14.3/deploy/static/provider/kind/deploy.yaml
kubectl wait -n ingress-nginx --for=condition=Available deployment/ingress-nginx-controller --timeout=180s

# 3. Deploy TaskHub: the namespace first, then what the workloads depend on
kubectl apply -f namespace/
kubectl apply -f config/ -f security/
kubectl apply -f database/ -f backend/ -f frontend/
kubectl apply -f networking/ -f daemonset/ -f jobs/ -f cronjob/

# 4. Check that everything is running
kubectl get pods -n taskhub -o wide
```

Ingress NGINX was [retired in March 2026](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/). It still works for this local lab, but a new production cluster should use a maintained controller or the Gateway API.

## Verify It Works

```bash
# Ingress: both paths return the NGINX welcome page
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
curl http://localhost:8080/task     # in a second terminal
curl http://localhost:8080/api

# RBAC: the agent can read Pods and nothing else
kubectl auth can-i list pods   -n taskhub --as=system:serviceaccount:taskhub:taskhub-agent   # yes
kubectl auth can-i delete pods -n taskhub --as=system:serviceaccount:taskhub:taskhub-agent   # no

# Self-healing: the Deployment replaces the deleted Pods
kubectl delete pod -n taskhub -l component=backend
kubectl get pods -n taskhub -l component=backend

# Persistence: the table survives the Pod being deleted
kubectl exec -n taskhub taskhub-db-0 -- psql -U taskhub -d taskhub -c 'CREATE TABLE demo (id int);'
kubectl delete pod -n taskhub taskhub-db-0
kubectl wait -n taskhub --for=condition=Ready pod/taskhub-db-0 --timeout=120s
kubectl exec -n taskhub taskhub-db-0 -- psql -U taskhub -d taskhub -c '\dt'
```

Remove the cluster with `kind delete cluster --name taskhub`.

## Kubernetes Resources Implemented

* Namespace — Isolates project resources.
* Deployments — Manages frontend and backend replicas.
* Services — Provides stable network access to workloads using ClusterIP.
* NodePort — Demonstrates exposing a Service through a node port.
* LoadBalancer — Demonstrates the LoadBalancer Service type.
* Ingress — Configures HTTP path-based routing through an NGINX Ingress Controller.
* StatefulSet — Runs the PostgreSQL database workload.
* PersistentVolumeClaim (PVC) — Requests persistent storage for database data.
* ConfigMap — Stores non-sensitive application configuration.
* Secret — Stores database credentials and other sensitive configuration for the lab.
* Jobs — Runs one-time and multi-completion tasks.
* CronJob — Schedules recurring maintenance tasks.
* DaemonSet — Runs a node-agent Pod on eligible cluster nodes.
* ServiceAccount, Role & RoleBinding — The node-agent DaemonSet runs as a ServiceAccount that can only read Pods in this namespace.
* Health Probes — Implements startup, readiness, and liveness checks.
* Resource Requests & Limits — Defines CPU and memory requirements for containers.

## Networking

The project demonstrates service discovery and traffic routing between Kubernetes workloads.

Ingress routing is configured as follows:

* /task → Frontend Service
* /api → Backend Service

The project also includes ClusterIP, NodePort, and LoadBalancer Service configurations.

Note: A LoadBalancer Service in a local Kind cluster may remain in a pending state unless a load-balancer implementation or additional local networking configuration is provided.

## Persistent Storage

The PostgreSQL workload uses a StatefulSet with a PersistentVolumeClaim requesting 1 GiB of storage.

This demonstrates how Kubernetes workloads can request persistent storage independently of a Pod’s lifecycle.

## Configuration & Security

* ConfigMap for non-sensitive environment configuration.
* Secret for lab database credentials.
* ServiceAccount, Role, and RoleBinding to demonstrate namespace-scoped permissions.
* Resource requests and limits to support predictable scheduling and resource usage.

Security note: The credentials in this lab are for demonstration purposes only. Do not commit real passwords, API tokens, or production secrets to a public repository.

## Troubleshooting

The project also provides practice with common Kubernetes troubleshooting commands:

```bash
kubectl get nodes
kubectl get pods -n taskhub -o wide
kubectl get deployments -n taskhub
kubectl get services -n taskhub
kubectl get endpoints -n taskhub
kubectl get pvc -n taskhub
kubectl get ingress -n taskhub
kubectl describe pod <pod-name> -n taskhub
kubectl logs <pod-name> -n taskhub
```

## Learning Objectives

Through this project, I practiced:

* Deploying and managing workloads in Kubernetes.
* Understanding Deployments, StatefulSets, and DaemonSets.
* Exposing applications through Services and Ingress.
* Managing configuration and sensitive values.
* Working with persistent storage.
* Scheduling tasks with Jobs and CronJobs.
* Applying basic RBAC permissions.
* Configuring health probes and resource requests/limits.
* Troubleshooting Kubernetes networking and workloads.

## Author

Ahmed Ayman

DevOps & Kubernetes Learning Project
