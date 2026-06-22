# Project 03: Zero-Trust AWS Landing Zone (Multi-Account)

> **Signal level:** Senior / Architect — *Start here if targeting architect roles*
> **Domain:** Security, Cloud Governance, Platform Engineering

---

## Problem

Single-account AWS setups are a security and operational liability at scale — blast radius is unlimited, billing is opaque, and guardrails are impossible to enforce consistently. The goal was to build a multi-account landing zone where security is structural, not procedural: you can't accidentally misconfigure your way into a breach because the platform prevents it.

---

## Architecture

![Architecture Diagram](./architecture/diagram.png)
> *(Diagram coming soon — see [blog post](#) for walkthrough)*

### Account structure

```
Root Management Account
├── Security OU
│   ├── Log Archive Account
│   └── Security Tooling Account
├── Infrastructure OU
│   └── Shared Services Account (networking, DNS)
├── Workloads OU
│   ├── Dev Account
│   ├── Staging Account
│   └── Production Account
└── Sandbox OU
    └── Individual sandbox accounts
```

### Key components

| Component | Role |
|-----------|------|
| AWS Control Tower | Landing zone orchestration, baseline guardrails |
| IAM Identity Center (SSO) | Centralized human access, no long-lived IAM users |
| Service Control Policies (SCPs) | Hard limits applied at OU level — cannot be overridden |
| AWS Verified Access | Zero-trust application access, replaces VPN |
| Security Hub | Aggregated security findings across all accounts |
| GuardDuty | Threat detection with cross-account aggregation |
| AWS Config + Config Rules | Continuous compliance evaluation |
| Lambda (remediation) | Automated response to findings |

---

## Design Decisions

**Why Control Tower over a DIY multi-account setup?**
Control Tower gives you a baseline that's maintained by AWS, with account factory and guardrails already built. DIY is more flexible but you're reinventing solved problems. Use Control Tower for the 80%, customize with SCPs and Account Factory for Terraform (AFT) for the rest.

**Why Verified Access instead of a VPN?**
VPNs grant network access. Verified Access grants *application* access — per-request, with identity and device posture evaluated each time. If a credential is compromised, the blast radius is one application, not the entire internal network.

**Why automated remediation via Lambda?**
Security findings without automated response are just noise. The pattern: GuardDuty finding triggers EventBridge rule → Lambda isolates the EC2 (removes from security group, takes a snapshot) → SNS notifies on-call → Systems Manager creates an incident. Human reviews, but the damage is contained in seconds.

---

## Results

- Account vending time: < 10 minutes (via Account Factory for Terraform)
- SCP library covers 15+ high-risk actions (disable CloudTrail, open S3 buckets, create root access keys, etc.)
- Mean time to contain a GuardDuty finding: **< 2 minutes** (automated)
- Zero long-lived IAM user credentials in use

---

## Stack

- AWS Organizations + Control Tower
- Account Factory for Terraform (AFT)
- IAM Identity Center
- Service Control Policies
- AWS Verified Access
- AWS Security Hub
- Amazon GuardDuty
- AWS Config + Config Rules
- EventBridge + Lambda
- Terraform

---

## Key Learnings

1. SCPs are deny-by-default at the OU level — test them in a sandbox OU first. Accidentally blocking `sts:AssumeRole` in a production OU will lock you out of everything.
2. Security Hub's "Security Score" is a useful KPI to track over time, but don't let perfect be the enemy of good — suppress findings that don't apply to your context.
3. IAM Identity Center permission sets should mirror your organizational roles, not be created ad-hoc per team. Define them once, apply widely.

---

## Full Writeup

[Read the deep-dive on Hashnode →](#)

---

*[← Back to portfolio](../../README.md)*
