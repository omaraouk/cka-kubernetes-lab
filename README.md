# CKA Kubernetes Lab

A hands-on study repository for preparing for the Certified Kubernetes Administrator (CKA) exam. It organizes practical Kubernetes administration exercises, manifests, and troubleshooting notes around the official CNCF CKA curriculum. The lab statuses describe study progress and do not claim certification readiness or mastery.

## Objectives

- Develop practical Kubernetes administration skills.
- Improve `kubectl` command proficiency.
- Build reusable declarative Kubernetes manifests.
- Practice systematic troubleshooting.
- Reinforce Kubernetes concepts through hands-on repetition.

## Lab Environment

- Kubernetes
- Minikube
- kubectl
- Docker
- macOS
- Git and GitHub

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
| 001 | [Workloads — Deployment Lifecycle](labs/01-workloads/README.md) | Practised |
| 002 | [Networking — Services and Networking](labs/02-networking/README.md) | Practised |
| 003 | [Ingress — HTTP Load Balancing](labs/03-ingress/README.md) | Studying |
| 004 | [Gateway API](docs/curriculum-tracker.md#lab-004-gateway-api) | Planned |
| 005 | [Scheduling](docs/curriculum-tracker.md#lab-005-scheduling) | Planned |
| 006 | [Persistent Storage](docs/curriculum-tracker.md#lab-006-persistent-storage) | Planned |
| 007 | [Configuration](docs/curriculum-tracker.md#lab-007-configuration) | Planned |
| 008 | [Cluster Administration](docs/curriculum-tracker.md#lab-008-cluster-administration) | Planned |
| 009 | [Cluster Troubleshooting](docs/curriculum-tracker.md#lab-009-cluster-troubleshooting) | Planned |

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
