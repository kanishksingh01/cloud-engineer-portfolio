# Project 04: FinOps Cost Intelligence Platform

> **Signal level:** All levels — high uniqueness, few candidates build this
> **Domain:** FinOps, Cost Engineering, Data Engineering

---

## Problem

AWS bills grow in the dark. Engineering teams don't know what they're spending, don't tag resources consistently, and only notice cost spikes in the monthly review — weeks after the damage is done. The goal was to build an internal platform that makes cost visible in real time, enforces tagging governance, and automates rightsizing recommendations with measurable ROI.

---

## Architecture

![Architecture Diagram](./architecture/diagram.png)
> *(Diagram coming soon — see [blog post](#) for walkthrough)*

### Key components

| Component | Role |
|-----------|------|
| Cost and Usage Reports (CUR) | Raw hourly cost data exported to S3 |
| Amazon Athena | SQL queries over CUR data |
| AWS Cost Explorer API | Anomaly detection, Savings Plans recommendations |
| Grafana | Cost dashboards per team/service/environment |
| AWS Config Rules | Tagging compliance enforcement |
| EventBridge + Lambda | Automated rightsizing of idle resources |
| SNS + Slack webhook | Weekly cost digest per team |
| Systems Manager | Safe automated stop/resize of flagged resources |

---

## Design Decisions

**Why CUR + Athena over Cost Explorer API alone?**
Cost Explorer API is great for quick queries but limited in granularity and flexibility. CUR exports every line item hourly — you can join it with your own resource metadata, slice by custom tags, and build any query you need. Athena makes it queryable without loading it into a database.

**Why Grafana over QuickSight?**
QuickSight is easier to set up but harder to customize and more expensive at scale. Grafana has better dashboard ergonomics for engineers, integrates with Athena via a plugin, and can be self-hosted. The team was already using Grafana for observability, so one tool for both.

**Why automated rightsizing via SSM instead of just recommendations?**
Recommendations that require human action have ~20% follow-through in practice. Automated rightsizing of resources with < 5% CPU utilization for 14 days — with a Slack notification and 24-hour opt-out window — drove actual savings instead of a backlog of tickets.

---

## Results

- **$X,XXX/month saved** through automated rightsizing (update with real number)
- Tagging compliance: from ~40% to 94% across all accounts within 6 weeks
- Cost anomaly alerts now fire within 1 hour of a spike (vs. monthly review)
- Weekly Slack digest adopted by 8 engineering teams

---

## Stack

- AWS Cost and Usage Reports (CUR)
- Amazon S3
- Amazon Athena
- AWS Cost Explorer API
- Grafana + Athena plugin
- AWS Config + Config Rules
- EventBridge + Lambda
- AWS Systems Manager
- SNS + Slack Webhooks
- Terraform

---

## Key Learnings

1. Tagging governance is a people problem, not a technical one. Config Rules create visibility; the weekly team digest creates accountability. Both together drove compliance.
2. CUR data is large — partition it by year/month/day in S3 and use Athena partition projection to keep query costs low.
3. The 24-hour opt-out window for automated rightsizing was critical for adoption. Without it, teams don't trust the automation and block it entirely.

---

## Full Writeup

[Read the deep-dive on Hashnode →](#)

---

*[← Back to portfolio](../../README.md)*
