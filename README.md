# CKA Kubernetes Lab

A hands-on study repository for preparing for the Certified Kubernetes Administrator (CKA) exam. It organizes practical Kubernetes administration exercises, manifests, and troubleshooting notes around the official CNCF CKA curriculum. The lab statuses describe study progress and do not claim certification readiness or mastery.

## Objectives

- Develop practical Kubernetes administration skills.
- Improve `kubectl` command proficiency.
- Build reusable declarative Kubernetes manifests.
- Practice systematic troubleshooting.
- Reinforce Kubernetes concepts through hands-on repetition.

## Curriculum baseline and environment

The [official CNCF CKA curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md) is **v1.37**, reviewed December 27, 2026. The current Minikube cluster runs Kubernetes **v1.33.1**. The local environment may differ from the exam environment in version, configuration, and available tools; check the current exam information when preparing.

- Use Minikube for resource-level exercises and application troubleshooting.
- Use multi-node kubeadm clusters for installation, upgrades, node maintenance, and cluster recovery.
- Use highly available kubeadm clusters for control-plane redundancy exercises.

Terraform, Ansible, and Proxmox are potential future infrastructure provisioning tools; their implementation is outside this branch. The current tooling also includes kubectl, Docker, macOS, Git, and GitHub.

## Official CKA Exam Domains and Weights

| Domain | Weight |
|---|---:|
| Cluster Architecture, Installation & Configuration | 25% |
| Workloads & Scheduling | 15% |
| Services & Networking | 20% |
| Storage | 10% |
| Troubleshooting | 30% |
| **Total** | **100%** |

The curriculum tracker maps each official competency to an existing or planned lab: [view the curriculum tracker](docs/curriculum-tracker.md). Source: [CNCF CKA curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md).

## Lab Index

| Lab | Topic | Status |
|---|---|---|
| 001 | [Deployment Lifecycle](labs/01-workloads/README.md) | Practised |
| 002 | [Services and Networking](labs/02-networking/README.md) | Practised |
| 003 | [Ingress and TLS](labs/03-ingress/README.md) | Practised |
| 004 | [Gateway API](docs/curriculum-tracker.md#lab-004-gateway-api) | Studying |
| 005 | [Scheduling and Resource Management](docs/curriculum-tracker.md#lab-005-scheduling-and-resource-management) | Planned |
| 006 | [Persistent Storage](docs/curriculum-tracker.md#lab-006-persistent-storage) | Planned |
| 007 | [ConfigMaps and Secrets](docs/curriculum-tracker.md#lab-007-configmaps-and-secrets) | Planned |
| 008 | [RBAC and Security](docs/curriculum-tracker.md#lab-008-rbac-and-security) | Planned |
| 009 | [Network Policies and CoreDNS](docs/curriculum-tracker.md#lab-009-network-policies-and-coredns) | Planned |
| 010 | [Workload Autoscaling](docs/curriculum-tracker.md#lab-010-workload-autoscaling) | Planned |
| 011 | [Helm, Kustomize, CRDs and Operators](docs/curriculum-tracker.md#lab-011-helm-kustomize-crds-and-operators) | Planned |
| 012 | [Cluster Installation with kubeadm](docs/curriculum-tracker.md#lab-012-cluster-installation-with-kubeadm) | Planned |
| 013 | [Cluster Lifecycle and High Availability](docs/curriculum-tracker.md#lab-013-cluster-lifecycle-and-high-availability) | Planned |
| 014 | [Cluster Troubleshooting](docs/curriculum-tracker.md#lab-014-cluster-troubleshooting) | Planned |
| 015 | [Timed CKA Practice](docs/curriculum-tracker.md#lab-015-timed-cka-practice) | Planned |

Troubleshooting belongs in every applicable lab, with Lab 014 providing focused cluster-level practice. See the [lab template](docs/lab-template.md) for future exercises.

## Learning Approach

Each lab follows a structured learning process:

1. Review Kubernetes concepts.
2. Complete hands-on exercises.
3. Diagnose and resolve configuration issues.
4. Repeat exercises to reinforce command recall.
5. Document observations and lessons learned.
6. Create reusable Kubernetes manifests.

## References

- [CNCF CKA curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [Certified Kubernetes Administrator](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- Kubernetes: Up and Running, 3rd Edition
