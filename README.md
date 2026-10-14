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
* ServiceAccount, Role & RoleBinding — Demonstrates Kubernetes RBAC and access control.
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

kubectl get nodes
kubectl get pods -n taskhub -o wide
kubectl get deployments -n taskhub
kubectl get services -n taskhub
kubectl get endpoints -n taskhub
kubectl get pvc -n taskhub
kubectl get ingress -n taskhub
kubectl describe pod <pod-name> -n taskhub
kubectl logs <pod-name> -n taskhub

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
