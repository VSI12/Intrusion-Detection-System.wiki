# Infrastructure as Code (Terraform)
This section covers how the entire AWS infrastructure for the Intrusion Detection System is provisioned using Terraform. It includes:

- Terraform project structure
- Key components and modules (VPC, ECS, ALB, etc.)
- Remote state and backend setup
- Security considerations
- Benefits and rationale behind using Terraform

## Project Structure

```text
terraform/
├── main.tf               # Root module - brings together all child modules
├── variables.tf          # Input variables shared across modules
├── outputs.tf            # Shared outputs from modules
├── backend.tf            # Remote state configuration (S3 + DynamoDB)
├── environments/         
│   └── dev.tfvars
├── environments/         # Environment-specific configurations (dev, staging, prod)
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   ├── staging/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   └── prod/
│       ├── main.tf
│       ├── variables.tf
│       ├── terraform.tfvars
│       └── backend.tf
├── modules/              # Custom reusable modules
│   ├── vpc/
│   ├── ecs/
│   ├── alb/
│   ├── ecr/
│   └── monitoring/