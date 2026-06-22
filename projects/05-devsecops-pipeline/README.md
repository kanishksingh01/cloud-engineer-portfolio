# Project 05: Event-Driven CI/CD Security Gate (DevSecOps Pipeline)

> **Signal level:** Mid-Senior / DevSecOps roles
> **Domain:** DevSecOps, CI/CD, Supply Chain Security

---

## Problem

Security reviews at the end of a release cycle are too slow and too late — vulnerabilities are expensive to fix after the fact, and manual reviews don't scale. The goal was to build a pipeline where security gates are automated, policy-driven, and fail fast: a build with a critical CVE never reaches production, and every deployed artifact has a traceable, signed bill of materials.

---

## Architecture

![Architecture Diagram](./architecture/diagram.png)
> *(Diagram coming soon — see [blog post](#) for walkthrough)*

### Pipeline stages

```
Code Push
  → SAST (static analysis)
  → IaC Scan (Checkov / tfsec)
  → Secret Detection
  → Build Container Image
  → Image Vulnerability Scan (Trivy)
  → SBOM Generation + Signing (Syft + Cosign)
  → Push to ECR
  → Deploy to Staging
  → DAST (OWASP ZAP)
  → Approval Gate
  → Deploy to Production
  → AWS Inspector V2 continuous scan
```

### Key components

| Component | Role |
|-----------|------|
| CodePipeline + CodeBuild | Pipeline orchestration and build execution |
| Checkov / tfsec | IaC misconfiguration detection |
| Trivy | Container image CVE scanning |
| OWASP ZAP | Dynamic application security testing against staging |
| AWS Inspector V2 | Continuous vulnerability scanning in ECR and on EC2 |
| Syft | SBOM generation (CycloneDX format) |
| Cosign | Image signing — cryptographic proof of build provenance |
| Secrets Manager | Automatic secret rotation |
| GitHub Issues (via Lambda) | Auto-created tickets for findings above threshold |

---

## Design Decisions

**Why block on CVSS > 7 instead of all CVEs?**
Blocking on any CVE creates alert fatigue and delays — popular base images always have low-severity findings that are either unexploitable or unpatched upstream. CVSS > 7 targets high/critical severity with a meaningful exploit path. Accepted exceptions are documented in a `.trivyignore` file in the repo, reviewed quarterly.

**Why SBOM + signing instead of just scanning?**
Scanning tells you what's in the image at build time. A signed SBOM proves *which* build produced *which* image and *what* was in it — essential for supply chain security (SLSA compliance) and post-incident forensics. Cosign + Sigstore gives you this without managing your own PKI.

**Why DAST in addition to SAST?**
SAST finds bugs in source code. DAST finds bugs in the *running application* — auth bypasses, injection points, misconfigurations that only appear at runtime. They catch different classes of vulnerabilities and complement each other.

---

## Results

- Critical CVEs blocked from reaching production: 100% (policy enforced, not advisory)
- Every ECR image has a signed SBOM — full supply chain traceability
- DAST catches ~3-5 runtime issues per sprint that SAST misses
- Mean time to open a remediation ticket after finding: **< 5 minutes** (automated)

---

## Stack

- AWS CodePipeline + CodeBuild
- Checkov / tfsec
- Trivy
- OWASP ZAP
- AWS Inspector V2
- Syft + Cosign (Sigstore)
- Amazon ECR
- AWS Secrets Manager
- EventBridge + Lambda
- GitHub Issues API
- Terraform

---

## Key Learnings

1. Start with advisory mode — log findings but don't block. Spend a sprint triaging what's real before you enforce. Otherwise the first blocked build creates a war room.
2. IaC scanning in the PR (pre-merge) is more valuable than scanning in the deploy pipeline. Fix the root cause, not the artifact.
3. SBOM generation adds ~30 seconds to build time. Worth it — you'll thank yourself the day a zero-day drops and you need to know which images are affected in minutes, not days.

---

## Full Writeup

[Read the deep-dive on Hashnode →](#)

---

*[← Back to portfolio](../../README.md)*
