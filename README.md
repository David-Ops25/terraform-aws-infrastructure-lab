# Terraform AWS Infrastructure Lab

[![Release](https://img.shields.io/badge/release-v1.0.0-blue)](https://github.com/David-Ops25/terraform-aws-infrastructure-lab/releases)
![Terraform](https://img.shields.io/badge/terraform-aws-7b42bc)
![IaC](https://img.shields.io/badge/iac-modular-success)

Portfolio-grade Terraform repository showcasing modular AWS infrastructure, EKS provisioning, CI/CD integration patterns, and remote state practices.

## Scope
- Provision foundational AWS infrastructure (VPC, networking, EC2)
- Build reusable Terraform modules for VPC, EC2, and EKS
- Create an EKS cluster and managed node group using Terraform
- Demonstrate CI/CD-aligned Terraform workflow examples
- Implement remote state with S3 backend and DynamoDB locking

## Repository Layout
- `modules/`: reusable infrastructure modules (`vpc`, `ec2`, `eks`)
- `examples/01-aws-infra-ec2-docker`: baseline infra and Docker bootstrap
- `examples/02-modularized-aws-infra`: module-based refactor
- `examples/03-eks-cluster`: Terraform-managed EKS provisioning
- `examples/04-cicd-jenkins-terraform`: CI/CD-oriented provisioning example
- `examples/05-remote-state`: team-safe backend and locking pattern
- `docs/`: architecture notes and work log evidence

## Prerequisites
- Terraform 1.6+
- AWS CLI configured (`aws configure`)
- IAM permissions for VPC, EC2, IAM, and EKS resources
- `kubectl` for EKS verification

## Usage Pattern
Each folder under `examples/` is an independent Terraform root module.

```bash
cd examples/01-aws-infra-ec2-docker
terraform init
terraform plan
terraform apply
```

## Quality and Operations Notes
- Patterns are organized around reviewable `plan -> apply -> destroy` workflows
- Remote state example is included for collaborative team use
- Resource teardown is required after testing to avoid unnecessary cloud costs
