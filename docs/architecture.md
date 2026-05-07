## Architecture diagram

```text
┌─────────────────────────────────────────────────────────────────────┐
│                             Internet                               │
└─────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
                     Public VPC Subnets (lab-vpc / public-a,b)
                                   │
                    ┌────────────────────────────────────────┐
                    │           Amazon API Gateway           │
                    │       (REST or HTTP API, /items)       │
                    │   - Stage: dev                         │
                    │   - Access logs → CloudWatch Logs      │
                    └────────────────────────────────────────┘
                                   │
                      HTTPS (GET/POST /items, JSON body)
                                   │
                                   ▼
                     ┌────────────────────────────────┐
                     │           AWS Lambda           │
                     │       Function: LabAppFn       │
                     │       Code: app/handler.py     │
                     │       Runtime: Python 3.x      │
                     │       Role: LabAppRole         │
                     │ Env: TABLE_NAME=lab-items      │
                     │ Logs: structured JSON to CW    │
                     └────────────────────────────────┘
                                   │
                  ┌────────────────┴─────────────────┐
                  │                                  │
                  │                                  │
            boto3 calls                        CloudWatch Logs
     (DynamoDB / S3 / CloudWatch)        (Lambda + API access logs)
                  │                                  │
                  ▼                                  ▼

      ┌───────────────────────────────┐     ┌───────────────────────────────┐
      │        Amazon DynamoDB        │     │      Amazon CloudWatch Logs   │
      │        Table: lab-items       │     │  - /aws/lambda/LabAppFn      │
      │  PK: id (string)              │     │    (structured JSON logs)    │
      │  Attributes:                  │     │  - API Gateway access logs   │
      │    - id                       │     │    (JSON access logs)        │
      │    - owner                    │     └───────────────────────────────┘
      │    - content                  │
      │    - created_at (ISO8601 UTC) │
      └───────────────────────────────┘


Shared AWS Account Plane (Storage, Audit, IAM)
───────────────────────────────────────────────

      ┌───────────────────────────────┐
      │          Amazon S3            │
      │  Bucket: lab-public-assets    │
      │  (INTENTIONAL MISCONFIG)      │
      │  - Public-read bucket policy  │
      │    Principal: "*"             │
      │    Action: s3:GetObject       │
      │    Resource:                  │
      │      arn:aws:s3:::            │
      │      lab-public-assets/*      │
      └───────────────────────────────┘

      ┌───────────────────────────────┐
      │          Amazon S3            │
      │     Bucket: lab-logs          │
      │  - CloudTrail destination     │
      │  - Versioning: ENABLED        │
      │  - NO default encryption      │
      │    (INTENTIONAL MISCONFIG)    │
      │  Objects: CloudTrail logs     │
      │    cloudtrail/AWSLogs/...     │
      └───────────────────────────────┘

      ┌───────────────────────────────┐
      │         AWS CloudTrail        │
      │   Trail: LabMultiRegion       │
      │   - Multi-region: TRUE        │
      │   - Mgmt events: ALL          │
      │   - Data events: optional     │
      │   - S3 dest: lab-logs         │
      └───────────────────────────────┘

IAM (Roles & Policies)
──────────────────────

  - LabAppRole
      • Trust: lambda.amazonaws.com
      • Policies:
          - DynamoDB read/write on lab-items
          - S3 access as required (lab-public-assets, lab-logs)
          - CloudWatch Logs write
      • Used by: Lambda LabAppFn

  - LabAdminRole  (INTENTIONAL MISCONFIG)
      • Attached policy: AdministratorAccess (AWS managed)
      • Tagged: intentional-misconfig=true
      • Represents an over-privileged admin role for later detection

VPC & Networking (lab-vpc)
──────────────────────────

  VPC: lab-vpc
    - CIDR: e.g. 10.0.0.0/16
    - Subnets:
        • Public subnets:
            - 10.0.0.0/24 (public-a)
            - 10.0.1.0/24 (public-b)
            - Route: 0.0.0.0/0 → Internet Gateway (igw-lab)
        • Private subnets:
            - 10.0.10.0/24 (private-a)
            - 10.0.11.0/24 (private-b)
            - Route: local only or via NAT (if added later)

  Security Groups:
    - api-sg
        • Inbound:
            - TCP 80 from 0.0.0.0/0
            - TCP 443 from 0.0.0.0/0
        • Outbound: all traffic allowed

    - private-sg
        • Inbound: none (default deny)
        • Outbound: all traffic allowed

    - insecure-sg  (INTENTIONAL MISCONFIG)
        • Inbound:
            - TCP 22 (or 8080/DB port) from 0.0.0.0/0
        • Outbound: all traffic allowed
        • Attached to: a tiny EC2/ENI in a public subnet
        • Purpose: simulate a “world-open SG” for future tools

Logging, Metrics, and Alarms
────────────────────────────

  - CloudWatch Logs:
      • /aws/lambda/LabAppFn  (structured app logs)
      • Dedicated API Gateway access log group (JSON)

  - CloudWatch Metrics & Dashboards:
      • Lambda Invocations, Errors, Duration, Throttles
      • API Gateway 4XX, 5XX, Latency
      • Optional: S3 lab-logs bucket size

  - CloudWatch Alarms (SNS → email):
      • Example: LambdaErrorRateHigh
          - Error rate > 1% over 5 minutes
      • Example: APIGateway5xxHigh
          - 5XX count > 1 over 5 minutes

CI/CD & Tooling
───────────────

  - AWS CDK (Python) in infra/
  - Makefile: bootstrap, synth, deploy, destroy, lint, test, smoke
  - GitHub Actions:
      • ci.yml:
          - lint-and-test: env bootstrap, black, mypy, pytest
          - infra-synth: cdk synth (+ optional cdk diff)
          - smoke: manual/API-triggered smoke_test.py
      • cd-preview.yml:
          - Deploys preview stack after manual approval
```
---

## File structure

```text
aws-security-playground/
  README.md                   # Overview, milestones, commands, demos, links to docs
  .gitignore
  Makefile                    # bootstrap/synth/deploy/destroy/lint/test/smoke targets
  requirements.txt            # Runtime Python deps (e.g. boto3)
  requirements-dev.txt        # Dev tools: pytest, black, mypy, etc.
  .env.example                # Example env vars (LAB_API_URL, AWS_PROFILE, REGION)

  app/
    __init__.py
    handler.py                # Lambda CRUD handler for /items

  infra/
    app.py                    # CDK app entry point
    aws_security_playground_stack.py
                              # VPC, subnets, SGs, API GW, Lambda, DynamoDB,
                              # S3 buckets, IAM roles, CloudTrail, metrics, alarms
    requirements.txt          # CDK Python dependencies
    cdk.json                  # CDK configuration
    README.md                 # Short description of infra stack & CDK usage

  docs/
    env_setup.md              # Python/AWS CLI setup, profile configuration
    api_contract.md           # /items API schema + request/response examples
    observability.md          # Lambda & API logs, CloudTrail, dashboards, alarms
    misconfigs.md             # S3/IAM/SG/CloudTrail misconfigs + remediation notes
    troubleshooting.md        # Common deployment/teardown & CI issues and fixes
    ci_cd.md                  # CI & CD/preview design, jobs, triggers, workflows
    threat_model_lab.md       # Threat model for this lab (assets, threats, paths)
    running_in_production.md  # Changes required to make this architecture prod-safe
    architecture.md           # Optional: Text diagram + narrative
    architecture_mermaid.md   # Optional: Mermaid diagram used in README
    adr/
      0000-index.md           # Index of ADRs with one-line summaries
      0001-iac-choice.md      # ADR: CDK vs Terraform vs console (IaC choice)

  scripts/
    bootstrap_dev_env.sh      # Script to set up local Python env + dev deps
    smoke_test.py             # Simple POST+GET /items smoke test using LAB_API_URL

  tests/
    test_handler.py           # Unit tests for Lambda CRUD handler logic

  .github/
    workflows/
      ci.yml                  # CI: lint, type-check, unit tests, smoke, CDK synth/diff
      cd-preview.yml          # CD: deploy preview stack (aws-security-playground-preview)
```

---
