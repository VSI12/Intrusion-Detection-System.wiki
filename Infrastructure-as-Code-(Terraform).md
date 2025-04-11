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
```
## Terraform Modules Breakdown

The infrastructure is modularized for clarity, reusability, and scalability. Each module is responsible for provisioning a key part of the AWS infrastructure.

### VPC Module
Handles network isolation and routing.
- **VPC:**
    - Single VPC with DNS hostnames and DNS support enabled.
- **Subnets:**
    - 2 **Public Subnets** for ALBs — one in each AZ.
    - 2 **Private Subnets** for ECS services — one in each AZ.
- **Networking:**
    - 1 **Internet Gateway(IGW)** is provisioned to give access to my public subnets within my VPC.
    - 4 **VPC Endpoints** are provided to give access to resources outside the VPC to the resources in the private subnets. 
      - `com.amazonaws.us-east-1.ecr.api`: enables communication with the ECR API to perform actions like listing the repositories.
      - `com.amazonaws.us-east-1.ecr.dkr`:Used for pushing and pulling Docker images to/from Amazon ECR. Required by ECS tasks or CI/CD systems interacting with ECR.
      - `com.amazonaws.us-east-1.logs`:Allows the ECS tasks or other services to send logs to Amazon CloudWatch Logs privately from within the VPC.
      - `com.amazonaws.us-east-1.s3`:enables private access to Amazon S3 from the VPC — useful for uploading/downloading files without exposing traffic to the internet.
    - Route tables are configured to associate correct traffic paths (IGW for public, NAT for private).

- 1 route table to route traffic from the public subnets to the Internet Gateway.
- VPC Endpoints, specifically the 
  - `com.amazonaws.us-east-1.ecr.api` 
  - `com.amazonaws.us-east-1.ecr.dkr`
  - `com.amazonaws.us-east-1.logs`
  - `com.amazonaws.us-east-1.s3`
- The private subnets ID's are explicitly defined in the interface endpoints.
- 1 route table to route traffic from the private subnets to the S3 Gateway endpoint.

**Variables.tf:** This file contains declarations for all the variables used in main.tf. The values for these variables will be defined in the `terraform.tfvars` file for in each environment.

**Outputs.tf:** This outputs various values such as the VPC ID, public and private subnet ID for use by other modules.