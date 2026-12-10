# Multi-Environment Azure Infrastructure with Terraform & CI/CD

This repository provisions isolated **Dev, QA, and Production** environments on Microsoft Azure using modular Terraform configurations, Azure Storage remote state locking, and a multi-stage Azure DevOps YAML pipeline.

## Architecture Overview

```text
Git Push (main)
      │
      ▼
Azure DevOps Pipeline
  ├── Stage 1: terraform init ──► Azure Storage Backend (Blob + Lease Lock)
  ├── Stage 2: terraform validate & plan
  ├── Manual Approval Gate (Environment Protection)
  └── Stage 3: terraform apply ──► Azure Resource Group
                                     ├── Virtual Network + AKS Subnet + NSG
                                     ├── Azure Key Vault (RBAC Enabled)
                                     └── Azure Kubernetes Service (Managed Identity)
```

## Repository Structure

```text
├── main.tf                           # Core Azure resources (RG, VNet, Subnet, NSG, Key Vault, AKS)
├── variables.tf                      # Input variables for environment isolation
├── providers.tf                      # AzureRM provider & remote state backend configuration
├── environments/
│   └── dev.example.tfvars            # Environment-specific sizing and CIDR parameters
└── azure-pipelines.yml               # Multi-stage CI/CD workflow with manual approval gate
```

## Key DevOps Practices Implemented
- **Remote State & Locking:** Configured `azurerm` backend in Azure Blob Storage to prevent concurrent state corruption across team runs.
- **Zero Hardcoded Secrets:** Uses SystemAssigned Managed Identity on AKS and RBAC authorization on Azure Key Vault.
- **Controlled Rollouts:** Enforces `terraform plan` inspection and a manual approval gate before `terraform apply` executes.
