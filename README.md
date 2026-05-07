# AWS Security Playground (Tier‑0 Lab)

> Mini production‑grade AWS environment that acts as the **canonical testbed** for all my later cloud‑security projects: Cloud Security Toolkit, Mini‑SIEM, Distributed Port Scanner, and AI‑Augmented Detection.

## Executive Summary

This repo defines a small, production‑shaped AWS environment entirely as code.  
It includes a VPC, API Gateway + Lambda CRUD API backed by DynamoDB, S3 buckets, IAM roles, CloudTrail, and CloudWatch logging.  
Several **misconfigurations are intentional** (public S3 bucket, over‑privileged IAM role, world‑open security group, unencrypted log bucket, and a region with no CloudTrail) so my security tools have realistic targets.  
All future cloud‑security projects in my roadmap use this lab as their **real AWS environment**, not synthetic JSON files, for demos, screenshots, and detection logic.  
The goal is to treat AWS Free Tier as a **strategic asset** and to show I can design, observe, and operate a small cloud footprint like a real team would.

## Milestones

- **P1.1 – Application**: API Gateway + Lambda CRUD over DynamoDB (`lab-items`) working end‑to‑end.
- **P1.2 – Logging**: CloudTrail and CloudWatch Logs capturing real API and Lambda activity.
- **P1.3 – Misconfigurations**: Public S3 bucket, over‑privileged IAM role, world‑open security group, unencrypted log bucket, and missing CloudTrail region all created and documented.
- **P1.4 – IaC & Lifecycle**: `make deploy` and `make destroy` create/destroy the entire lab via AWS CDK.
- **P1.5 – Documentation**: Architecture diagram, threat sketch, and demo scenarios explaining how later tools (Toolkit, Mini‑SIEM, scanner, AI assistant) interact with this lab.

## Non-goals

- This lab is **not** a production environment and must never host real customer or sensitive data.
- It is intentionally **insecure in specific ways** (S3, IAM, security groups, CloudTrail coverage) so that security tools can detect and explain those issues.
- It is **not** a full application; the app layer is deliberately minimal so focus stays on AWS posture, logs, and misconfigurations.
- It is scoped to a single AWS account and a small footprint to stay within Free Tier and avoid unnecessary cost.

## Free Tier & Cost Controls

This lab must stay within AWS Free Tier and avoid surprise bills.

- **Budget**  
  - AWS Cost Budget named `LabBudget` at **1 USD / month**.  
  - Email alerts configured at 80%, 90% & 100% usage.

- **Regions**  
  - Primary lab region: `ap-south-1` (all core resources).  
  - Secondary “bad” region (for missing CloudTrail) will be introduced later as part of P1.3.

- **Operational habits**  
  - Prefer `make deploy` / `make destroy` over manual console changes.  
  - Keep Lambda invocations and DynamoDB usage within Free Tier.  
  - Tear down the lab when not actively testing.

> Detailed local environment setup (Python, AWS CLI, profiles) will live in `docs/env_setup.md`.

## How this lab fits into my broader roadmap

This is **Project 1 – AWS Security Playground** in my multi‑year roadmap.

It provides a consistent AWS target environment for:

- **Distributed Port Scanner & Recon Engine (Project 2, Rust)** – scans world‑open security groups like `insecure-sg`.
- **TCP/HTTP/DNS Tools Pack (Project 3)** – probes services and latencies of resources in this VPC.
- **Cloud Security Toolkit v1 + Expansion (Projects 6 & 8)** – evaluates IAM, S3, security groups, and CloudTrail posture on this account.
- **Mini‑SIEM v1 + Rule Packs (Projects 7 & 9)** – ingests CloudTrail and CloudWatch logs from this lab to fire detection rules.
- **Log Collector Agent, Docker Linter, Unified Dashboard, AI Assistant** – all use this lab as the starting “customer environment” for demos and testing.

Instead of synthetic JSON or fake logs, every security tool I build will run against this **real AWS lab**.
