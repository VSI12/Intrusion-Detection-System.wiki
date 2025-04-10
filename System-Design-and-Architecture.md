# System Design and Architecture

## Overview
The **System Design and Architecture** of the Intrusion Detection System (IDS) is built to be scalable, fault-tolerant, and highly available. It uses a combination of AWS services, Docker containers, and machine learning models to process network data and detect anomalies. The architecture is designed to handle large volumes of incoming data, provide analysis, and ensure high availability.

## Architecture Diagram
![Intrusion-Detection-System-Architecture drawio](https://github.com/user-attachments/assets/b08e8549-f43c-484a-b39f-a8400e6bbe93)

## Core Components

### 1. **Frontend (Flask Web Application)**
   - **Role:** The Flask web application serves as the user interface where users can upload network traffic data and view the results of the machine learning classification.
   - **Why Flask?** Flask was chosen because it is lightweight and easy to set up, with a minimal footprint. It also supports serving RESTful APIs, which is perfect for this project.
   - **Deployment:** The Flask app is containerized using Docker, allowing it to be easily deployed on AWS EC2 instances.
   
### 2. **Machine Learning Model (ML Model)**
   - **Role:** The trained machine learning model classifies network traffic data as either normal or an intrusion based on the patterns learned from the NSL-KDD dataset.
   - **Why ML?** Using a machine learning model provides flexibility in detecting various types of attacks, especially novel or evolving threats that may not be covered by traditional rule-based systems.
   - **Model Deployment:** The model is deployed as a serialized `.joblib` file, and inference is performed by the Flask application when new data is uploaded.

### 3. **AWS EC2 (Compute)**
   - **Role:** EC2 instances are used to host the Flask web application and run machine learning inference tasks. EC2 allows for flexible compute resources based on demand.
   - **Why EC2?** EC2 provides full control over the environment, offering a balance between flexibility and cost. It’s well-suited for the Flask application, which does not require specialized hardware or serverless functionality.
   - **Scaling:** EC2 Auto Scaling groups can be set up to handle traffic spikes, ensuring that enough instances are available during high-demand periods.

### 4. **AWS S3 (File Storage)**
   - **Role:** S3 is used to store the uploaded network traffic files before they are processed.
   - **Why S3?** S3 is highly durable and scalable, making it the ideal choice for storing files. It also integrates easily with other AWS services, such as Lambda and SQS, for event-driven processing.
   - **Event Notifications:** When a file is uploaded to S3, an event notification triggers the next stage in the data processing pipeline.

### 5. **AWS Lambda (Serverless Data Processing)**
   - **Role:** Lambda functions are used to preprocess the uploaded data. When a file is uploaded to S3, it triggers a Lambda function that handles tasks such as data validation and transformation.
   - **Why Lambda?** Lambda offers a serverless architecture that eliminates the need to manage infrastructure for small, event-driven tasks. It’s cost-efficient and scales automatically with demand.
   - **Integration with S3:** Lambda is automatically triggered by S3 upload events, ensuring that data processing starts as soon as a file is uploaded.

### 6. **AWS SQS (Queue for Data Flow)**
   - **Role:** AWS SQS is used to decouple the components of the system by providing a queue for data to be processed asynchronously.
   - **Why SQS?** SQS helps in buffering and managing the flow of data between services. It provides reliable message queuing, ensuring that no data is lost and enabling retry mechanisms if processing fails.
   - **Integration with Lambda and EC2:** Lambda functions send messages to SQS once data is preprocessed, and EC2 instances retrieve these messages to run ML inference.

### 7. **AWS RDS (Relational Database)**
   - **Role:** RDS is used to store metadata and logs related to network traffic and detection results.
   - **Why RDS?** RDS is a fully managed relational database service that provides ease of management, scalability, and support for SQL queries. It allows for storing structured data like logs and user information, which can be queried for reporting or auditing purposes.
   - **Database Type:** PostgreSQL or MySQL could be used based on preference and the need for advanced querying capabilities.

### 8. **AWS CloudWatch (Monitoring and Logging)**
   - **Role:** CloudWatch is used for monitoring the health of the application and logging events, such as errors and file processing status.
   - **Why CloudWatch?** CloudWatch integrates well with other AWS services and provides powerful monitoring and logging capabilities. It helps ensure that the system is functioning as expected, and alerts can be set up for any anomalies or failures.
   - **Metrics:** Metrics like EC2 CPU utilization, S3 bucket activity, Lambda execution times, and more are monitored.
