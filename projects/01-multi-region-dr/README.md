# Project 01: Multi-Region Active-Active DR with Chaos Engineering

> **Signal level:** Senior / Architect
> **Domain:** Reliability Engineering, Disaster Recovery

---

## Problem

Most DR setups are passive — a standby region that *might* work when you need it. Teams discover gaps only during actual outages. The goal here was to build a genuinely active-active architecture with verified RTO < 5 minutes and RPO < 30 seconds, and to *prove it* through automated chaos experiments.

---

## Architecture

![Architecture Diagram](./architecture/diagram.png)
> *(Diagram coming soon — see [blog post](#) for walkthrough)*

### Key components

| Component | Role |
|-----------|------|
| Route53 (latency routing + health checks) | Active traffic split across regions, automatic failover |
| Aurora Global Database | Sub-second replication lag, < 1min regional promotion |
| S3 Cross-Region Replication | Object durability across regions |
| AWS Fault Injection Simulator (FIS) | Scheduled chaos experiments |
| CloudWatch Synthetics | Continuous synthetic monitoring from both regions |
| Systems Manager Automation | Runbook-as-code for failover and recovery |

---

## Design Decisions

**Why active-active over active-passive?**
Active-passive means your DR region is untested under real load. Active-active forces you to solve real distributed systems problems (split-brain, cross-region latency, data consistency) — and when failover happens, traffic just shifts, it doesn't cold-start.

**Why FIS over manual chaos tests?**
Manual chaos tests happen once. FIS experiments are scheduled, version-controlled, and repeatable. They live alongside the infrastructure code.

**Why CloudWatch Synthetics?**
Alerts on metrics tell you something broke. Synthetics tell you the *user experience* broke. The distinction matters for RTO measurement.

---

## Results

- RTO: **< 4 minutes** (measured via FIS experiment)
- RPO: **< 20 seconds** (Aurora Global DB replication lag)
- Chaos experiments run on schedule without human intervention
- Failover and recovery fully automated via SSM Automation

---

## Stack

- AWS Route53
- Amazon Aurora Global Database
- Amazon S3 (CRR)
- AWS Fault Injection Simulator
- CloudWatch Synthetics
- AWS Systems Manager Automation
- Terraform (IaC)

---

## Key Learnings

1. Aurora Global DB promotion is fast but *not instant* — you need health check TTLs tuned to match or you'll fail over before Aurora is ready.
2. Route53 health check intervals + evaluation periods directly control your real-world RTO ceiling. Tune these first.
3. FIS experiment templates should be stored in version control like any other infra resource — not created ad-hoc in the console.

---

## Full Writeup

[Read the deep-dive on Hashnode →](#)

---

*[← Back to portfolio](../../README.md)*
