# Security Test: Failing Checkov on Purpose

## Test objective
Prove a pull request is blocked when `block_public_policy` is `false`.
 
## Baseline (secure)
- Branch: `main`
- Expected: checks CKV_AWS_53, 54, 55, 56 pass.
- Evidence: [ADD LINK TO GREEN ACTIONS RUN]
 
## Negative test (never deploy)
- Branch: `test/detect-public-policy`
- File: `infra/main.tf`
- Change: `block_public_policy = false`
- Expected: Checkov CKV_AWS_54 fails; pull-request check turns red.
- Evidence: [ADD LINK TO FAILED PR CHECK]
 
## Remediation
- Change: restore `block_public_policy = true`
- Expected: same pull-request check becomes green.
- Evidence: [ADD LINK TO SUCCESSFUL PR CHECK]

## Security explanation
The failed check represents a permissive S3 public-policy control.
Static analysis catches the configuration before deployment.
 
## Limitations
- The negative branch was NOT applied to AWS.
- Passing four controls does NOT mean the bucket passes all security checks.
- Terraform CI scans source; it does not examine live AWS drift.


