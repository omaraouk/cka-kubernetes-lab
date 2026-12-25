# CKA Curriculum Tracker

This tracker maps the competencies in the [official CNCF CKA curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md) to this repository's existing and planned labs. Status is per competency and describes study progress; it does not mean the competency is mastered.

| Status | Meaning |
|---|---|
| Planned | No hands-on practice is documented yet. |
| Studying | Study or practice is in progress, or the mapped lab is not yet complete. |
| Practised | Hands-on practice is documented; this does not imply mastery. |
| Reviewed | A review after practice is explicitly documented. |

## Cluster Architecture, Installation & Configuration (25%)

| Domain | Competency | Lab | Study status |
|---|---|---|---|
| Cluster Architecture, Installation & Configuration | Manage role based access control (RBAC) | [Lab 008 — Cluster Administration](#lab-008-cluster-administration) | Planned |
| Cluster Architecture, Installation & Configuration | Prepare underlying infrastructure for installing a Kubernetes cluster | [Lab 008 — Cluster Administration](#lab-008-cluster-administration) | Planned |
| Cluster Architecture, Installation & Configuration | Create and manage Kubernetes clusters using kubeadm | [Lab 008 — Cluster Administration](#lab-008-cluster-administration) | Planned |
| Cluster Architecture, Installation & Configuration | Manage the lifecycle of Kubernetes clusters | [Lab 008 — Cluster Administration](#lab-008-cluster-administration) | Planned |
| Cluster Architecture, Installation & Configuration | Implement and configure a highly-available control plane | [Lab 008 — Cluster Administration](#lab-008-cluster-administration) | Planned |
| Cluster Architecture, Installation & Configuration | Use Helm and Kustomize to install cluster components | [Lab 008 — Cluster Administration](#lab-008-cluster-administration) | Planned |
| Cluster Architecture, Installation & Configuration | Understand extension interfaces (CNI, CSI, CRI, etc.) | [Lab 008 — Cluster Administration](#lab-008-cluster-administration) | Planned |
| Cluster Architecture, Installation & Configuration | Understand CRDs, install and configure operators | [Lab 008 — Cluster Administration](#lab-008-cluster-administration) | Planned |

## Workloads & Scheduling (15%)

| Domain | Competency | Lab | Study status |
|---|---|---|---|
| Workloads & Scheduling | Understand application deployments and how to perform rolling update and rollbacks | [Lab 001 — Workloads](../labs/01-workloads/README.md) | Studying |
| Workloads & Scheduling | Use ConfigMaps and Secrets to configure applications | [Lab 007 — Configuration](#lab-007-configuration) | Planned |
| Workloads & Scheduling | Configure workload autoscaling | [Lab 001 — Workloads](../labs/01-workloads/README.md) | Planned |
| Workloads & Scheduling | Understand the primitives used to create robust, self-healing, application deployments | [Lab 001 — Workloads](../labs/01-workloads/README.md) | Practised |
| Workloads & Scheduling | Configure Pod admission and scheduling (limits, node affinity, etc.) | [Lab 005 — Scheduling](#lab-005-scheduling) | Planned |

## Services & Networking (20%)

| Domain | Competency | Lab | Study status |
|---|---|---|---|
| Services & Networking | Understand connectivity between Pods | [Lab 002 — Networking](../labs/02-networking/README.md) | Practised |
| Services & Networking | Define and enforce Network Policies | [Lab 002 — Networking](../labs/02-networking/README.md) | Planned |
| Services & Networking | Use ClusterIP, NodePort, LoadBalancer service types and endpoints | [Lab 002 — Networking](../labs/02-networking/README.md) | Practised |
| Services & Networking | Use the Gateway API to manage Ingress traffic | [Lab 004 — Gateway API](#lab-004-gateway-api) | Planned |
| Services & Networking | Know how to use Ingress controllers and Ingress resources | [Lab 003 — Ingress](../labs/03-ingress/README.md) | Studying |
| Services & Networking | Understand and use CoreDNS | [Lab 002 — Networking](../labs/02-networking/README.md) | Studying |

## Storage (10%)

| Domain | Competency | Lab | Study status |
|---|---|---|---|
| Storage | Implement storage classes and dynamic volume provisioning | [Lab 006 — Persistent Storage](#lab-006-persistent-storage) | Planned |
| Storage | Configure volume types, access modes and reclaim policies | [Lab 006 — Persistent Storage](#lab-006-persistent-storage) | Planned |
| Storage | Manage persistent volumes and persistent volume claims | [Lab 006 — Persistent Storage](#lab-006-persistent-storage) | Planned |

## Troubleshooting (30%)

| Domain | Competency | Lab | Study status |
|---|---|---|---|
| Troubleshooting | Troubleshoot clusters and nodes | [Lab 009 — Cluster Troubleshooting](#lab-009-cluster-troubleshooting) | Planned |
| Troubleshooting | Troubleshoot cluster components | [Lab 009 — Cluster Troubleshooting](#lab-009-cluster-troubleshooting) | Planned |
| Troubleshooting | Monitor cluster and application resource usage | [Lab 009 — Cluster Troubleshooting](#lab-009-cluster-troubleshooting) | Planned |
| Troubleshooting | Manage and evaluate container output streams | [Lab 009 — Cluster Troubleshooting](#lab-009-cluster-troubleshooting) | Planned |
| Troubleshooting | Troubleshoot services and networking | [Lab 002 — Networking](../labs/02-networking/README.md) | Practised |

## Planned Lab Topics

The existing planned topics remain represented in the tracker: scheduling, persistent storage, configuration and Secrets, RBAC and security, cluster administration, and cluster troubleshooting. They are mapped to the revised lab numbers below. No exercise results are implied by these plans.

### Lab 004 Gateway API

**Status:** Planned

Study Gateway API resources and traffic management, aligned with the curriculum competency for using Gateway API to manage Ingress traffic.

### Lab 005 Scheduling

**Status:** Planned

Study Pod admission and scheduling, including resource limits and node affinity.

### Lab 006 Persistent Storage

**Status:** Planned

Study StorageClasses, dynamic provisioning, volume types, access modes, reclaim policies, PersistentVolumes, and PersistentVolumeClaims.

### Lab 007 Configuration

**Status:** Planned

Study application configuration with ConfigMaps and Secrets. This retains the previously planned Configuration and Secrets topic.

### Lab 008 Cluster Administration

**Status:** Planned

Study the official cluster architecture and administration competencies, including RBAC, infrastructure preparation, kubeadm, cluster lifecycle, high availability, Helm, Kustomize, extension interfaces, CRDs, and operators. This retains the previously planned RBAC and Security and Cluster Administration topics.

### Lab 009 Cluster Troubleshooting

**Status:** Planned

Study cluster and node troubleshooting, component health, resource monitoring, container output streams, and service/network troubleshooting.
