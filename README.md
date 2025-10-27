# Terraform Two-Region EC2 Setup with Nginx

## 🧩 Overview
This project creates **2 EC2 instances in 2 different AWS regions** using **Terraform**:
- **us-east-1 (N. Virginia)**
- **us-west-2 (Oregon)**

Each instance automatically installs and runs **Nginx** using the `user_data` script.

---

## 🧰 Tech Stack
- Terraform
- AWS EC2
- AWS CLI

---
Validate and Format Code

terraform fmt
terraform validate


Apply Configuration

terraform apply -auto-approve


Outputs
Terraform will display both instance public IPs after creation:

region1_instance_ip = "13.220.104.97"
region2_instance_ip = "34.214.255.142"


Test in Browser

http://13.220.104.97
 → “Hello from us-east-1”

http://34.214.255.142
 → “Hello from us-west-2”
## ⚙️ Steps to Reproduce

1. **Initialize Terraform**
   ```bash
   terraform init

