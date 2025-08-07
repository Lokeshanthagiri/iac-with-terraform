# Task 3 - Infrastructure as Code (IaC) with Terraform

## 🚀 Objective

Provision a local Docker container (Nginx) using Terraform.

## 🧰 Tools Used

- Terraform (~> v3 Docker Provider)
- Docker

## 📁 Files

- `main.tf`: Terraform configuration file
- `execution logs.txt`: Contains output from `terraform init`, `validate`, `apply`, `state list`, and `destroy`

## 📌 Steps Performed

1. Created a `main.tf` file to define the Docker image and container resources.
2. Initialized Terraform using `terraform init`
3. Validated the configuration with `terraform validate`
4. Applied the configuration using `terraform apply`
5. Verified the container was running using `docker ps`
6. Listed state using `terraform state list`
7. Destroyed the infrastructure using `terraform destroy`

## ✅ Outcome

Nginx container was successfully provisioned and exposed at `http://localhost:8080`. Verified via browser.

## 🔗 Submission

All files and logs are included in this folder and pushed to GitHub as per task instructions.