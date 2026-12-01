# Project notes for Claude Code

This repo provisions an AWS EKS cluster with Terraform and deploys a demo app with GitHub Actions + Helm.

## Conventions
- Region: ap-south-1 (Mumbai). Name prefix: `demo-eks`.
- Terraform: use `terraform-aws-modules` where possible; run `terraform fmt -recursive` after every change.
- Never hard-code AWS keys or secrets. Pipelines authenticate with OIDC via the `AWS_ROLE_ARN` secret.
- Keep costs low: single NAT gateway, t3.medium nodes, destroy after practice.

## Before suggesting a change
- Explain what the change does and why, in simple terms — the owner is using this project to learn and for interviews.
- Run `terraform validate` and `helm lint helm/demo-app` when those tools are available.
