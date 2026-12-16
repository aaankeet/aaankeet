# Hi, I'm Ankit 👋

## 🛡️ Cloud Security Engineer — AWS Security · IAM · Terraform · DevSecOps

I build **hands-on AWS security projects** — from hardened multi-account IAM architecture to event-driven threat detection and self-remediating incident response pipelines. I don't just study security fundamentals; I deploy them as working systems with Terraform and automate what most teams do manually.

---

### 🔍 What I Work On

- 🚨 **Threat Detection Engineering** — GuardDuty findings, CloudTrail telemetry, and SSH auth logs turned into classified, actionable incidents via EventBridge + Lambda
- ⚡ **Automated Incident Response** — SOAR-style playbooks that quarantine compromised EC2 instances, auto-restore S3 Block Public Access, and track cases in DynamoDB
- 🔐 **IAM & Identity Security** — cross-account role chaining with MFA + ExternalId, least-privilege audits, stale-key and MFA-less user detection
- 🧱 **DevSecOps & IaC Security** — shift-left pipelines with Checkov, custom Semgrep rules, and GitHub Actions security gates
- 🌐 **Network Hardening** — segmented three-tier VPCs, private endpoints, and centralized logging as code
- 🎯 **Threat Modeling** — STRIDE analysis, attack-path mapping, and detection engineering for cloud workloads

---

### 🚀 Featured Projects

| 📦 Project | 🎯 What It Does | 🧰 Stack |
|---|---|---|
| **[aws-ec2-incident-response](https://github.com/aaankeet/aws-ec2-incident-response)** | Full detection & response lab — controlled SSH attack simulation on EC2, log-based detection with configurable thresholds, GuardDuty findings routed through EventBridge, automatic instance quarantine via security-group replacement | `Python` `Boto3` `Lambda` `GuardDuty` `Terraform` |
| **[aws-incident-response](https://github.com/aaankeet/aws-incident-response)** | Event-driven S3 auto-remediation — CloudTrail + EventBridge trigger investigation, findings are risk-classified, and MEDIUM-risk misconfigurations are auto-remediated by restoring S3 Block Public Access with post-fix verification | `Python` `Lambda` `CloudTrail` `EventBridge` `DynamoDB` |
| **[iam-security-audit-boto3](https://github.com/aaankeet/iam-security-audit-boto3)** | Serverless IAM auditor — daily scans for direct AdministratorAccess, console users without MFA, and stale access keys, with severity-tagged SNS reports | `Python` `Boto3` `EventBridge` `SNS` `Terraform` |
| **[CloudSecurityProjects](https://github.com/aaankeet/CloudSecurityProjects)** | 5-project AWS security portfolio — cross-account IAM with MFA/ExternalId, secure three-tier VPC as code, CI/CD security pipeline, hands-on cloud security audit, and a full STRIDE threat model of an e-commerce platform | `Terraform` `IAM` `VPC` `Prowler` `STRIDE` |
| **[secure-cicd-pipeline](https://github.com/aaankeet/secure-cicd-pipeline)** | Shift-left security gates — GitHub Actions workflows for container scanning, Checkov IaC scanning, custom Semgrep rules (hardcoded secrets, eval, sensitive logging), and pre-commit enforcement | `GitHub Actions` `Checkov` `Semgrep` `Terraform` |

> 🛠️ Every repo ships with Terraform IaC, detection logic, and architecture documentation.

---

### 🧰 Security Toolbox

**☁️ AWS Security** — GuardDuty · CloudTrail · EventBridge · Security Hub · IAM · KMS · CloudWatch · DynamoDB · SNS · SSM

**🐍 Detection & Response** — Python · Boto3 · Lambda · Step Functions · Sigma

**🏗️ Infrastructure as Code** — Terraform · CloudFormation · Checkov · Semgrep · pre-commit

**📐 Practices** — Least Privilege · CIS Benchmarks · Zero Trust · STRIDE Threat Modeling · Secure SDLC · Incident Response Playbooks

---

### 📜 Certifications

- 🏅 `ISC2 CC`
- 🏅 `Google Cybersecurity Professional Certificate`
- 🏅 [CyberWarFare Labs - Cloud Security Fundamentals](https://labs.cyberwarfare.live/credential/achievement/6b2277196bb2b728d6e71ba0)

---

### 📫 Let's Connect

I'm **open to Cloud Security Engineer roles** — if you're hiring or want to talk, reach out:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aaankeet)
[![Email](https://img.shields.io/badge/Email-D14836.svg?style=flat&logo=gmail&logoColor=white)](mailto:thatboyankit@gmail.com)
