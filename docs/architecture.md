# Architecture and Security Decisions
 
## Data flow
```mermaid
flowchart LR
  A[Terraform change]
  A --> B[GitHub pull request]
  B --> C[GitHub Actions]
  C --> D[terraform fmt and validate]
  D --> E[Checkov S3 public access checks]
  E --> F{Pass?}
  F -->|Yes| G[Review and merge]
  F -->|No| H[Fix misconfiguration]
```
 
## Why these controls?
Four `aws_s3_bucket_public_access_block` flags reduce the risk of
unintended public access. This repo enforces Checkov CKV_AWS_53-56.
 
## Why no AWS credentials in GitHub?
Terraform syntax checking and static Checkov analysis do not require
cloud access. This avoids putting privileged credentials in CI.
 
## Known gaps
CI does not inspect deployed bucket policies, organization-level rules,
identity permissions or live drift. A broader Checkov scan may identify
other hardening recommendations not enforced by this narrowly scoped gate.


