📦 Secure Cloud-Native Web App on Azure (Terraform + AKS + Helm + Vault)

This project deploys a secure, production-ready cloud application using:

Terraform → Infrastructure as Code

Azure Kubernetes Service (AKS) → Orchestrating containers

Helm → Application deployment and versioning

HashiCorp Vault → Secret management + dynamic secrets

Azure Container Registry (ACR) → Image storage

GitHub Actions (optional) → CI/CD automation

The purpose of this repository is to build a real-world, end-to-end DevOps workflow including cloud provisioning, Kubernetes deployment, and secure secret handling.

📁 Repository Structure
.
├── infra/        # Terraform to build Azure infrastructure
├── helm/         # Helm charts for app deployment
├── vault/        # Vault configs, roles, policies
├── app/          # Source code for sample web application
└── docs/         # Architecture diagrams, notes, screenshots

🧱 Technologies Used

Microsoft Azure

Terraform

Kubernetes (AKS)

Helm

HashiCorp Vault

Docker

Git & GitHub

🚀 Current Status:

🔹 Step 1 — Repo Initialized
🔹 Starting Terraform setup…

Stay tuned as the project progresses.

🔄 Commit the README
git add README.md
git commit -m "Added initial README"
git push origin main