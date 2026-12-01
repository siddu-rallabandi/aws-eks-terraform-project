# AWS EKS with Terraform and GitHub Actions

Provisions a production-style Amazon EKS cluster with Terraform and deploys a containerised app to it through a GitHub Actions pipeline using Helm.

## Architecture

```
GitHub push ──► GitHub Actions ──(OIDC, no stored keys)──► AWS
                    │
                    ├── terraform.yml : fmt → validate → plan → apply
                    └── app.yml       : docker build → push to ECR → helm upgrade
                                                                     │
   VPC (2 AZs)                                                       ▼
   ├── Public subnets  : NAT gateway, AWS load balancer  ◄── users
   └── Private subnets : EKS managed node group (t3.medium) running the app pods
```

## What's in the repo

| Path | Purpose |
|------|---------|
| `terraform/` | VPC, EKS cluster, node group, ECR repository |
| `app/` | Simple nginx web app and Dockerfile |
| `helm/demo-app/` | Helm chart: Deployment (2 replicas, probes, limits) + LoadBalancer Service |
| `.github/workflows/terraform.yml` | Infra pipeline: plan on pull request, apply/destroy on manual run |
| `.github/workflows/app.yml` | App pipeline: build, push to ECR, deploy to EKS |

## Key design choices

- **Community modules** (`terraform-aws-modules/vpc` and `/eks`) instead of hand-written resources, the same as most real teams.
- **Private worker nodes** — nodes have no public IPs; only the load balancer is public.
- **Single NAT gateway** to keep practice costs low (use one per AZ in production).
- **OIDC authentication** from GitHub Actions to AWS — no long-lived access keys stored in GitHub.
- **Image tagged with the git commit SHA**, so every deployment is traceable to a commit.
- **Default tags** on every resource for cost tracking.

## How to run it

### 1. Prerequisites (on your laptop)
AWS CLI, Terraform ≥ 1.5, kubectl, Helm, and an AWS account with admin access.

### 2. Run Terraform locally first
```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan
terraform apply        # ~15 minutes
```
Then connect kubectl using the command printed in the `configure_kubectl` output.

### 3. (Optional) Remote state
Create an S3 bucket, uncomment the `backend "s3"` block in `terraform/versions.tf`, and run `terraform init -migrate-state`.

### 4. Enable the pipelines
1. In AWS IAM, add GitHub as an OIDC identity provider (`token.actions.githubusercontent.com`).
2. Create an IAM role that trusts this repo and has the permissions it needs.
3. In GitHub: **Settings → Secrets and variables → Actions**, add `AWS_ROLE_ARN`.
4. Push a change to `app/` — the app pipeline builds and deploys it.
5. Get the URL: `kubectl get svc demo-app` (EXTERNAL-IP column).

## ⚠️ Cost warning

EKS control plane, the NAT gateway and two t3.medium nodes cost roughly **$5–6 per day**. Always destroy when you finish practising:

```bash
helm uninstall demo-app      # removes the load balancer first
cd terraform && terraform destroy
```

## Possible extensions
- Argo CD for GitOps deployments
- Prometheus + Grafana monitoring via Helm
- Trivy / tfsec security scans in the pipeline
- Horizontal Pod Autoscaler and Cluster Autoscaler / Karpenter
