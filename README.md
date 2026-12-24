# Secure AWS Infrastructure with Terraform

[![Terraform security scan](https://github.com/mtb0x0/secure-aws-infra-terraform/actions/workflows/security-scan.yml/badge.svg)](https://github.com/mtb0x0/secure-aws-infra-terraform/actions/workflows/security-scan.yml)

**Security engineering case study | AWS infrastructure as code | Preventive CI control**

## Objective

Prevent an infrastructure change from reaching the main branch when it fails a defined security requirement, and retain evidence that the control blocks an unsafe change and accepts its remediation.

The reference implementation focuses on accidental public S3 exposure. A small VPC, S3 and IAM configuration provides realistic context for the control without presenting the repository as a complete production AWS baseline. The CI workflow performs static Terraform analysis, not deployment.

## Results and evidence

On August 9, 2026, I submitted a Terraform change and used the same Checkov gate to demonstrate both an unsafe initial state and its remediation:

| Evidence | Control outcome |
| --- | --- |
| [Before remediation](https://github.com/mtb0x0/secure-aws-infra-terraform/actions/runs/31291738520) | Checkov S3 public-access gate failed |
| [After remediation](https://github.com/mtb0x0/secure-aws-infra-terraform/actions/runs/31291786250) | The same gate passed |
| [Pull request #1](https://github.com/mtb0x0/secure-aws-infra-terraform/pull/1) | Review history for the associated change |
| [December 23 main-branch run](https://github.com/mtb0x0/secure-aws-infra-terraform/actions/runs/51439309178) | Security workflow completed successfully |

The enforced Checkov policy is `CKV2_AWS_6` (S3 public access block). Other Terraform findings are surfaced in report-only mode. A green workflow is evidence that the selected gate passed, **not** evidence that the full configuration has no security findings.

## Architecture and threat model

```text
Pull request
    └── GitHub Actions (read-only repository permissions)
        ├── Checkov: CKV2_AWS_6 (blocking)
        └── Checkov: full Terraform scan (report-only)

Terraform root module
    ├── VPC: public and private subnets in separate AZs
    ├── S3: public-access controls, encryption and versioning
    └── IAM: EC2-assumable role, scoped to the project bucket
```

| Risk addressed | Implemented design | Validation boundary |
| --- | --- | --- |
| Accidental public object storage | All four bucket-level public-access block settings | Explicit blocking S3 check in CI |
| Data protection in storage | Default S3 server-side encryption and versioning | Static infrastructure configuration; runtime behavior not verified here |
| Overly broad object-store access | Separate bucket and object permissions permitting only list, get and put on the project bucket | IAM policy can be inspected statically; no live access or policy-combination testing |
| Unintended direct internet routing | Separate public/private subnet routing; only public subnet has an internet-gateway route | No live network, workload, or reachability testing |
| CI supply-chain changes | Commit-SHA-pinned actions, recorded AWS provider version and checksums, read-only repository token, no persisted checkout credentials | Action pinning does not make transitive tools, container tags or hosted runner images immutable |

The threat model is scoped to configuration mistakes and review-time regression. It does not model account compromise, malicious privileged administrators, workload compromise, cross-account access, or changes made independently of Terraform.

## CI security gate

The [workflow](.github/workflows/security-scan.yml) runs on pull requests and pushes to `main`. It:

1. Checks out code using a read-only repository token.
2. Fails the job when the S3 public-access check fails.
3. Runs a broader Checkov scan even if the gate fails, with additional findings reported rather than enforced.

Maintain the **Checkov S3 public-access gate** job as a required branch protection or ruleset check. Findings from the report-only scan still need an owner, risk assessment and disposition before broader enforcement.

Dependabot is configured for weekly GitHub Actions and Terraform dependency updates. Proposed upgrades should be reviewed for upstream changes and validated before merge.

## Reproduce the static checks

Requirements: Terraform 1.6 or later and Checkov. Use an isolated environment and the Checkov version used by the pinned CI action for closest parity.

From the repository root:

```shell
terraform fmt -check -recursive
terraform init -backend=false -input=false -lockfile=readonly
terraform validate

# Enforced policy: should return a nonzero exit code for an unsafe change.
checkov -d . --framework terraform --check CKV2_AWS_6

# Report-only review of all Terraform findings.
checkov -d . --framework terraform --soft-fail
```

The provider lockfile records the selected AWS provider and its checksums; do not regenerate it silently when reviewing unrelated code. These commands validate local configuration and may download tooling or provider packages. No AWS account access, plan or apply is required for these static checks.

## Scope, limitations and production considerations

- The selected S3 gate is intentionally narrow; other findings are not automatically blocked.
- The repository is a lab/reference implementation, not a certification, comprehensive AWS landing zone, or claim of production readiness.
- Runtime controls, effective account-level policies, drift and operational monitoring have not been demonstrated by this gate.
- Terraform state is local by design. A production environment would require a protected remote backend, encryption, versioning, access restrictions and state locking.
- Region, resource naming, CIDR ranges and security requirements must be tailored to the deployment environment. A production deployment would also require review of organizational guardrails, service logging, access policies, incident response and ongoing security monitoring.
- Never commit Terraform state, credentials, or variable files containing secrets.

## Repository layout

| Path | Purpose |
| --- | --- |
| `main.tf`, `versions.tf`, `variables.tf` | Root configuration and provider constraints |
| `modules/vpc/` | Network segmentation and routes |
| `modules/s3/` | Bucket and security settings |
| `modules/iam/` | Role and resource-scoped permissions |
| `.terraform.lock.hcl` | Provider selection and checksums |
| `.github/workflows/security-scan.yml` | Preventive control and wider scan |
| `.github/dependabot.yml` | Dependency update configuration |

## License

No license has been selected for this repository yet. Public visibility should not be treated as an open-source license.
