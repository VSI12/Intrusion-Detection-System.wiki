# System Design and Architecture

## Overview
The **System Design and Architecture** of the Intrusion Detection System (IDS) is built to be scalable, fault-tolerant, and highly available. It uses a combination of AWS services, Docker containers, and machine learning models to process network data and detect anomalies. The architecture is designed to handle large volumes of incoming data, provide analysis, and ensure high availability.

## Architecture Diagram
![Intrusion-Detection-System-Architecture drawio](https://github.com/user-attachments/assets/b08e8549-f43c-484a-b39f-a8400e6bbe93)

## Core Components

This section describes the major AWS services and components used in the system, along with the reasoning behind their inclusion in the architecture.

### 1. **Amazon ECS with Fargate**
- **What:** Container orchestration service running serverless containers.
- **Why:** Fargate eliminates the need to manage EC2 instances and scales containers automatically. Two separate ECS services are used:
  - **Next.js Frontend**: Deployed in private subnets behind an Application Load Balancer.
  - **Flask Backend**: Also deployed in private subnets, behind its own ALB.
- **Benefit:** Isolation between services, simplified scaling, cost-efficient serverless model.

### 2. **Application Load Balancers (ALBs)**
- **What:** Layer 7 load balancers for routing HTTP/HTTPS traffic.
- **Why:** Two ALBs are used:
  - One in front of the Next.js frontend
  - One in front of the Flask backend
- **Benefit:** Enables intelligent routing and ensures public access is controlled via Route 53 and security groups.

### 3. **Route 53**
- **What:** AWS DNS and domain management service.
- **Why:** Routes domain traffic to the frontend ALB.
- **Benefit:** Seamless domain name resolution and potential for routing policies (e.g., latency-based).

### 4. **VPC with Public and Private Subnets**
- **What:** Isolated network environment with segmented subnets.
- **Why:** Public subnets house ALBs; private subnets isolate the ECS tasks (containers).
- **Benefit:** Improved security and network control.

### 5. **Amazon ECR**
- **What:** Private container registry for storing Docker images.
- **Why:** Stores production-ready images for both the Next.js and Flask applications.
- **Benefit:** Tight integration with ECS, secure, scalable, and version-controlled deployments.

### 6. **Amazon S3**
- **What:** Object storage service.
- **Why:** Stores files such as uploaded datasets and result graphs (optional, for future iterations).
- **Benefit:** Scalable, durable storage with event integration (e.g., Lambda, SQS) if reintroduced.

### 7. **Amazon CloudWatch**
- **What:** Monitoring and observability service.
- **Why:** Tracks metrics, logs, and performance of ECS services and infrastructure.
- **Benefit:** Centralized visibility and alarms for production reliability.

### 8. **Amazon DynamoDB (Optional / Future)**
- **What:** Serverless NoSQL database.
- **Why:** Can be used to store user records, classification results, or audit logs.
- **Benefit:** Scales seamlessly with minimal configuration and is suitable for fast, low-latency access.

### 9. **VPC Endpoints**
- **What:** Private links to AWS services from within the VPC.
- **Why:** Ensures secure communication between ECS and services like S3, ECR, and DynamoDB without traversing the internet.
- **Benefit:** Increased security and reduced latency.


## Data Flow

1. **User Interaction:** The user uploads a file through the Next.js frontend interface.
2. **File Handling (/tmp):** The uploaded file is sent to the backend Flask API, where it is temporarily stored in the container’s `/tmp` directory.
3. **Preprocessing:** The backend preprocesses the file, transforming it into a format that is compatible with the machine learning model.
4. **ML Inference:** The preprocessed data is passed to the trained ML model, which classifies the network traffic.
5. **Result Retrieval:** The classification result is returned to the frontend via the API and displayed to the user.


