# Project 02: GitOps-Native EKS Platform with Policy Enforcement

> **Signal level:** Mid-Senior / Platform Engineer
> **Domain:** Platform Engineering, Kubernetes

---

## Problem

Teams scaling on Kubernetes hit the same wall: ad-hoc `kubectl apply` commands, inconsistent environments between staging and production, no guardrails on what gets deployed, and node scaling that either over-provisions or can't keep up. The goal was to build a platform where Git is the single source of truth for everything — including the AWS infrastructure underneath.

---

## Architecture

![Architecture Diagram](./architecture/diagram.png)
> *(Diagram coming soon — see [blog post](#) for walkthrough)*

### Key components

| Component | Role |
|-----------|------|
| EKS | Managed Kubernetes control plane |
| Karpenter | Node autoscaling based on pending pod requirements |
| ArgoCD | GitOps controller — cluster state reconciled from Git |
| Crossplane | Provision AWS resources (RDS, S3, etc.) via Kubernetes manifests |
| OPA / Gatekeeper | Admission control — policy-as-code enforced at deploy time |
| Argo Rollouts | Progressive delivery: canary and blue/green strategies |
| Terraform | Bootstrap: VPC, EKS cluster, IAM, IRSA |

---

## Design Decisions

**Why Crossplane instead of Terraform for AWS resources?**
Crossplane lets app teams provision their own RDS instances or S3 buckets via Kubernetes manifests, without needing Terraform access or a platform team ticket. The platform team defines the allowed "Compositions" (like a policy), teams self-serve within those bounds.

**Why Karpenter over Cluster Autoscaler?**
Cluster Autoscaler scales node groups — you have to pre-define them. Karpenter reads pending pod requirements and provisions the *exact* instance type that fits. Faster scale-up, better bin-packing, lower cost.

**Why OPA/Gatekeeper over namespace RBAC alone?**
RBAC controls who can do what. Gatekeeper controls what is allowed to exist. Required labels, no privileged containers, no latest image tags, resource limits enforced — RBAC can't express these constraints.

---

## Results

- Zero manual `kubectl apply` in production — 100% GitOps
- Node provisioning time reduced by ~60% vs Cluster Autoscaler
- Policy violations caught at PR review time (via Conftest in CI), not at deploy time
- Self-service infra provisioning for app teams via Crossplane Compositions

---

## Stack

- Amazon EKS
- Karpenter
- ArgoCD
- Crossplane + AWS Provider
- OPA / Gatekeeper + Conftest
- Argo Rollouts
- Terraform
- Helm

---

## Key Learnings

1. ArgoCD app-of-apps pattern is the right way to manage many applications — one root app manages all child apps declaratively.
2. Crossplane Compositions are powerful but have a steep learning curve. Start with simple ones (S3, Parameter Store) before tackling RDS.
3. Gatekeeper's audit mode vs enforcement mode is your friend — run in audit for a sprint before enforcing to understand the blast radius.

---

## Full Writeup

[Read the deep-dive on Hashnode →](#)

---

*[← Back to portfolio](../../README.md)*
