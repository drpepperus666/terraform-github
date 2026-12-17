# Terraform GitHub lab

This project manages a public GitHub repository, branch protection, a collaborator, and a webhook for practical work 13.

## Requirements

- Terraform 1.6 or newer (validated with Terraform 1.13.5)
- GitHub Provider 6.7.5; 6.7.2 fails provider internal validation (`destroy_on_drift`)
- A GitHub token available as `GITHUB_TOKEN` in the shell environment

## Setup

1. Copy `terraform.tfvars.example` to `terraform.tfvars` and replace all three placeholders with the owner login, consenting reviewer login, and HTTPS webhook URL.
2. Export a short-lived GitHub token in `GITHUB_TOKEN`; do not store it in this repository.
3. Run `terraform init`, `terraform fmt`, and `terraform validate`.
4. Review `terraform plan -out=lab.tfplan`; apply only the inspected plan with `terraform apply lab.tfplan`.

Terraform state and saved plans can contain sensitive data. This repository ignores both; keep local state protected and out of Git. A new deployment requires the repository name to be available. Existing infrastructure needs its matching state or a deliberate import before Terraform can manage it.
