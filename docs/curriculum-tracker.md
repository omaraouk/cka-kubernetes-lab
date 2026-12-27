# CKA Curriculum Tracker

This tracker maps the competencies in the [official CNCF CKA curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md) to this repository's existing and planned labs. Status is per competency and describes study progress; it does not mean the competency is mastered.

| Status | Meaning |
|---|---|
| Planned | No hands-on practice is documented yet. |
| Studying | Study or practice is in progress, or the mapped lab is not yet complete. |
| Practised | Hands-on practice is documented; this does not imply mastery. |
| Reviewed | A review after practice is explicitly documented. |

## Curriculum baseline

The [CNCF curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md) is v1.37, reviewed December 27, 2026. Current Minikube Kubernetes version: v1.33.1. The local environment may differ from the exam environment; see the [environment strategy](../README.md#curriculum-baseline-and-environment).

## Cluster Architecture, Installation & Configuration (25%)

| Domain | Competency | Lab | Study status |
|---|---|---|---|
| Cluster Architecture, Installation & Configuration | Manage role based access control (RBAC) | [Lab 008 — RBAC and Security](#lab-008-rbac-and-security) | Planned |
| Cluster Architecture, Installation & Configuration | Prepare underlying infrastructure for installing a Kubernetes cluster | [Lab 012 — kubeadm](#lab-012-cluster-installation-with-kubeadm) | Planned |
| Cluster Architecture, Installation & Configuration | Create and manage Kubernetes clusters using kubeadm | [Lab 012 — kubeadm](#lab-012-cluster-installation-with-kubeadm) | Planned |
| Cluster Architecture, Installation & Configuration | Manage the lifecycle of Kubernetes clusters | [Lab 013 — Lifecycle and HA](#lab-013-cluster-lifecycle-and-high-availability) | Planned |
| Cluster Architecture, Installation & Configuration | Implement and configure a highly-available control plane | [Lab 013 — Lifecycle and HA](#lab-013-cluster-lifecycle-and-high-availability) | Planned |
| Cluster Architecture, Installation & Configuration | Use Helm and Kustomize to install cluster components | [Lab 011 — Cluster components](#lab-011-helm-kustomize-crds-and-operators) | Studying |
| Cluster Architecture, Installation & Configuration | Understand extension interfaces (CNI, CSI, CRI, etc.) | [Lab 012 — CNI and CRI](#lab-012-cluster-installation-with-kubeadm); [Lab 006 — CSI](#lab-006-persistent-storage) | Planned |
| Cluster Architecture, Installation & Configuration | Understand CRDs, install and configure operators | [Lab 011 — Cluster components](#lab-011-helm-kustomize-crds-and-operators) | Studying |

## Workloads & Scheduling (15%)

| Domain | Competency | Lab | Study status |
|---|---|---|---|
| Workloads & Scheduling | Understand application deployments and how to perform rolling update and rollbacks | [Lab 001 — Workloads](../labs/01-workloads/README.md) | Practised |
| Workloads & Scheduling | Use ConfigMaps and Secrets to configure applications | [Lab 007 — ConfigMaps and Secrets](#lab-007-configmaps-and-secrets) | Planned |
| Workloads & Scheduling | Configure workload autoscaling | [Lab 010 — Workload Autoscaling](#lab-010-workload-autoscaling) | Planned |
| Workloads & Scheduling | Understand the primitives used to create robust, self-healing, application deployments | [Lab 001 — Workloads](../labs/01-workloads/README.md) | Practised |
| Workloads & Scheduling | Configure Pod admission and scheduling (limits, node affinity, etc.) | [Lab 005 — Scheduling and Resource Management](#lab-005-scheduling-and-resource-management) | Planned |

## Services & Networking (20%)

| Domain | Competency | Lab | Study status |
|---|---|---|---|
| Services & Networking | Understand connectivity between Pods | [Lab 002 — Networking](../labs/02-networking/README.md) | Practised |
| Services & Networking | Define and enforce Network Policies | [Lab 009 — Network Policies and CoreDNS](#lab-009-network-policies-and-coredns) | Planned |
| Services & Networking | Use ClusterIP, NodePort, LoadBalancer service types and endpoints | [Lab 002 — Networking](../labs/02-networking/README.md) | Practised |
| Services & Networking | Use the Gateway API to manage Ingress traffic | [Lab 004 — Gateway API](../labs/04-gateway-api/README.md) | Practised |
| Services & Networking | Know how to use Ingress controllers and Ingress resources | [Lab 003 — Ingress](../labs/03-ingress/README.md) | Practised |
| Services & Networking | Understand and use CoreDNS | [Lab 002 — DNS practice](../labs/02-networking/README.md); [Lab 009 — CoreDNS](#lab-009-network-policies-and-coredns) | Studying |

## Storage (10%)

| Domain | Competency | Lab | Study status |
|---|---|---|---|
| Storage | Implement storage classes and dynamic volume provisioning | [Lab 006 — Persistent Storage](#lab-006-persistent-storage) | Planned |
| Storage | Configure volume types, access modes and reclaim policies | [Lab 006 — Persistent Storage](#lab-006-persistent-storage) | Planned |
| Storage | Manage persistent volumes and persistent volume claims | [Lab 006 — Persistent Storage](#lab-006-persistent-storage) | Planned |

## Troubleshooting (30%)

| Domain | Competency | Lab | Study status |
|---|---|---|---|
| Troubleshooting | Troubleshoot clusters and nodes | [Lab 014 — Cluster Troubleshooting](#lab-014-cluster-troubleshooting) | Planned |
| Troubleshooting | Troubleshoot cluster components | [Lab 014 — Cluster Troubleshooting](#lab-014-cluster-troubleshooting) | Planned |
| Troubleshooting | Monitor cluster and application resource usage | [Lab 014 — Cluster Troubleshooting](#lab-014-cluster-troubleshooting) | Planned |
| Troubleshooting | Manage and evaluate container output streams | [Lab 014 — Cluster Troubleshooting](#lab-014-cluster-troubleshooting) | Planned |
| Troubleshooting | Troubleshoot services and networking | [Lab 002 — Networking](../labs/02-networking/README.md); [Lab 004 — Gateway API](../labs/04-gateway-api/README.md) | Practised |

## Progress notes

- Rolling updates and rollbacks are Practised. [Lab 001](../labs/01-workloads/README.md) documents the rolling update but ends during that exercise; a rollback walkthrough and its results remain to be documented. Ingress controllers and resources are Practised in [Lab 003](../labs/03-ingress/README.md).
- Gateway API practice and troubleshooting are documented in [Lab 004](../labs/04-gateway-api/README.md).
- Helm and CRDs have been explored through [Envoy Gateway installation in Lab 004](../labs/04-gateway-api/README.md#1-install-and-verify-prerequisites); Kustomize and operators still require practice. Both combined competencies remain Studying.
- DNS and service discovery were explored in [Lab 002](../labs/02-networking/README.md); further CoreDNS practice is planned in Lab 009.

## Lab roadmap

Troubleshoot in every applicable lab: inspect symptoms, identify a cause, repair it, and verify the result. Lab 014 adds focused cluster-level scenarios rather than postponing troubleshooting until then.

Existing experience includes [Service selector mismatches, incorrect targetPort values, empty EndpointSlices, and CrashLoopBackOff](../labs/02-networking/README.md), plus [TLS certificate verification failures](../labs/03-ingress/README.md). [Lab 004](../labs/04-gateway-api/README.md#troubleshooting-scenarios) documents incorrect HTTPRoute backend references, Gateway address assignment failures, and cross-namespace route attachment failures.

### Lab 004 Gateway API

**Status:** Practised. [Lab 004](../labs/04-gateway-api/README.md) documents Gateway and HTTPRoute traffic management, backend references, address assignment, and cross-namespace route attachment troubleshooting.

### Lab 005 Scheduling and Resource Management

**Status:** Planned. Practise Pod admission, resource requests and limits, node affinity, scheduling failures, and diagnosis.

### Lab 006 Persistent Storage

**Status:** Planned. Practise StorageClasses, dynamic provisioning, volume types, access modes, reclaim policies, PVs and PVCs; explore the CSI interface and storage failures.

### Lab 007 ConfigMaps and Secrets

**Status:** Planned. Configure applications with ConfigMaps and Secrets and diagnose configuration errors.

### Lab 008 RBAC and Security

**Status:** Planned. Manage RBAC and investigate authorization failures.

### Lab 009 Network Policies and CoreDNS

**Status:** Planned. Define and enforce NetworkPolicies, investigate connectivity, and configure and troubleshoot CoreDNS.

### Lab 010 Workload Autoscaling

**Status:** Planned. Configure workload autoscaling and diagnose metrics or scaling failures.

### Lab 011 Helm Kustomize CRDs and Operators

**Status:** Planned. Install cluster components with Helm and Kustomize; inspect CRDs and install and configure operators. Investigate installation and reconciliation failures. Earlier Helm and CRD exploration is noted above; the lab itself is planned.

### Lab 012 Cluster Installation with kubeadm

**Status:** Planned. Prepare infrastructure and create and manage a multi-node kubeadm cluster; explore CNI networking and CRI runtimes and diagnose installation failures.

### Lab 013 Cluster Lifecycle and High Availability

**Status:** Planned. Practise upgrades, node maintenance, cluster recovery, and highly available control-plane configuration and redundancy.

### Lab 014 Cluster Troubleshooting

**Status:** Planned. Diagnose clusters, nodes, and components; monitor cluster and application resource usage, evaluate container output streams, and troubleshoot services and networking.

### Lab 015 Timed CKA Practice

**Status:** Planned. Combine independent, timed administration and troubleshooting exercises across the curriculum, then review results and repeat weak areas.
