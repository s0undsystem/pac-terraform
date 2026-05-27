# pac-terraform

Policy-as-code evaluation for AWS Terraform plans using Open Policy Agent.

## Purpose

This lab runs policies against an AWS Terraform plan via Conftest. It also forces AWS variants into the policy library because the original GCP-typed rules do not match AWS resource types. The library survives the cloud change because the control IDs stay the same.

## Architecture

```
workspace                    policy-gate.sh                  CI ()
──────────────────          ────────────────────────         ──────────────
terraform plan -out=tfplan ─▶ terraform show -json            ─▶ on every PR:
                                 plan.json                     run policy-gate.sh,
                                 conftest test                  fail closed on any
                                 --policy policies              violation

[Terraform config with negative test (file titled broken)]
  broken/main.tf
  broken/variables.tf
  broken/outputs.tf
       |
       | terraform init
       | terraform plan -out tfplan
       | terraform show -json tfplan > ../plan.json
       v
[Terraform plan JSON]
  plan.json
       |
       | conftest test --policy policies plan.json
       v
[Conftest policy evaluation]
  policies/ac3_no_public.aws.rego
  policies/cm6_required_tags.aws.rego
  policies/sc28_encryption.aws.rego
       |
       | pass = no violations
       | fail = violations block merge
       v
[Compliance result]
```

## Policies

### AC-3: Access Enforcement
- Control: NIST 800-53 AC-3
- Applies to `aws_s3_bucket`
- Checks that every bucket has a matching `aws_s3_bucket_public_access_block`
- Required flags:
  - `block_public_acls = true`
  - `block_public_policy = true`
  - `ignore_public_acls = true`
  - `restrict_public_buckets = true`
- Failure message includes the bucket address and notes missing or incomplete public access block configuration.

### CM-6: Configuration Settings
- Control: NIST 800-53 CM-6
- Applies to:
  - `aws_s3_bucket`
  - `aws_dynamodb_table`
  - `aws_lambda_function`
  - `aws_kms_key`
  - `aws_cloudtrail`
- Checks that resources include required tags
- Required tags:
  - `Project`
  - `Environment`
  - `ManagedBy`
  - `ComplianceScope`
- Failure message lists missing tags and recommends adding them or using provider `default_tags`.

### SC-28: Encryption at Rest
- Control: NIST 800-53 SC-28
- Applies to `aws_s3_bucket`
- Checks that every bucket has a matching `aws_s3_bucket_server_side_encryption_configuration`
- The rule matches resources that reference the bucket by address or bucket ID.
- Failure message identifies the bucket and recommends adding server-side encryption configuration.

## Prerequisites

- OPA installed
- Terraform >= 1.6
- AWS credentials configured in environment variables:
  - `AWS_ACCESS_KEY_ID`
  - `AWS_SECRET_ACCESS_KEY`
  - `AWS_SESSION_TOKEN` (if required)
  - `AWS_DEFAULT_REGION`
- IAM permissions to plan AWS resources and call `sts:GetCallerIdentity`
- `terraform init` will install the AWS and random providers defined in `broken/main.tf`

## Usage

### 1. Generate the Terraform plan

From `terraform/pac-terraform/broken`:

```sh
cd terraform/pac-terraform/broken
terraform init
terraform plan -out tfplan
terraform show -json tfplan > ../plan.json
```

### 2. Run Conftest policy evaluation

From `terraform/pac-terraform`:

```sh
cd terraform/pac-terraform
conftest test --policy policies plan.json
```

For debugging or alternate evaluation, the same policies can be evaluated with OPA directly:

```sh
opa eval -d policies -i plan.json 'data.compliance.ac3.deny'
opa eval -d policies -i plan.json 'data.compliance.cm6.deny'
opa eval -d policies -i plan.json 'data.compliance.sc28.deny'
```

### 3. Interpret the output

- Empty `deny` set means the policy passed.
- Non-empty `deny` set means a violation exists.
- Each violation includes the control ID, resource address, and remediation guidance.
- In a fail-closed gate, any violation should block merge or CI progression.

Example output:

```json
{
  "result": [
    {
      "expressions": [
        {
          "value": {
            "deny": [
              "[AC-3] aws_s3_bucket.vault: missing or incomplete aws_s3_bucket_public_access_block. All four flags must be true.",
              "[SC-28] aws_s3_bucket.vault: aws_s3_bucket has no matching aws_s3_bucket_server_side_encryption_configuration. Remediation: add one referencing this bucket."
            ]
          }
        }
      ]
    }
  ]
}
```

## Fail-closed gate

This lab is designed so policy enforcement becomes a gate in the Terraform workflow. A deliberately broken plan in `broken/` demonstrates the expected behavior:

- `terraform plan -out=tfplan` generates a plan with policy violations
- `terraform show -json tfplan > plan.json` serializes the plan
- `conftest test --policy policies plan.json` evaluates the policies
- any violation causes the gate to fail and should block merge

The broken sample is a practical demonstration of this gate. The control IDs remain stable across clouds, so the same policy framework can support AWS and GCP variants.

## Fix violations and re-evaluate

1. Review the `deny` messages.
2. Update Terraform configuration in `broken/main.tf` or other module files.
3. Regenerate the plan:

```sh
cd terraform/pac-terraform/broken
terraform plan -out tfplan
terraform show -json tfplan > ../plan.json
```

4. Re-run OPA evaluation.
5. Repeat until all `deny` sets are empty.

## Policy testing

Unit tests are located in `policies/tests/`.

Run tests with:

```sh
cd terraform/pac-terraform
opa test policies -v
```

## Project structure

```
terraform/pac-terraform/
  plan.json
  policies/
    ac3_no_public.aws.rego
    cm6_required_tags.aws.rego
    sc28_encryption.aws.rego
    tests/
      ac3_no_public_test.rego
      cm6_required_tags_test.rego
      sc28_encryption_test.rego
  broken/
    main.tf
    outputs.tf
    plan.json
    tfplan
    variables.tf
```
