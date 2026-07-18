# 🚀 AWS Serverless Web Application

> A fully serverless web application built on AWS using Amazon S3, AWS Lambda, API Gateway, and DynamoDB.

---

# 📖 Project Overview

This project demonstrates how to build and deploy a fully serverless web application on AWS without managing traditional servers.

The frontend is hosted as a static website on Amazon S3, while backend business logic is implemented using AWS Lambda functions exposed through Amazon API Gateway. Application data is stored in Amazon DynamoDB, providing a scalable NoSQL database solution.

This architecture minimizes operational overhead while delivering scalability, high availability, and cost efficiency.

---

# 🏗️ Solution Architecture

![Architecture Diagram](architecture/architecture-diagram.png)

---

# 📐 Architecture Flow

```text
                User
                  │
                  ▼
          Amazon S3 Static Website
                  │
                  ▼
           Amazon API Gateway
                  │
                  ▼
            AWS Lambda Function
                  │
                  ▼
          Amazon DynamoDB Table
```

---

# ☁️ AWS Services Used

| AWS Service        | Purpose                        |
| ------------------ | ------------------------------ |
| Amazon S3          | Static website hosting         |
| AWS Lambda         | Serverless backend logic       |
| Amazon API Gateway | REST API management            |
| Amazon DynamoDB    | NoSQL database                 |
| IAM                | Access control and permissions |
| CloudWatch         | Monitoring and logging         |

---

# ⭐ Key Features

* Fully Serverless Architecture
* Static Website Hosting
* REST API Integration
* Event-Driven Backend
* No Server Management
* Highly Scalable
* Cost Efficient
* Managed NoSQL Database

---

# 📂 Repository Structure

```text
AWS-Serverless-Web-Application
│
├── architecture
│   └── architecture-diagram.png
│
├── documentation
│   ├── architecture.md
│   └── deployment-guide.md
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# 🚀 Deployment Workflow

### 1. Create Amazon S3 Bucket

* Enable Static Website Hosting
* Upload frontend files
* Configure bucket policy

### 2. Create DynamoDB Table

* Define partition key
* Configure capacity mode

### 3. Create Lambda Function

* Implement business logic
* Assign IAM execution role

### 4. Configure API Gateway

* Create REST API
* Connect API methods to Lambda
* Enable CORS

### 5. Connect Frontend

* Call API Gateway endpoints
* Display responses from DynamoDB

### 6. Validate Deployment

* Access S3 website
* Test API endpoints
* Verify data storage

---

# 🔒 Security

* IAM Roles
* Least Privilege Access
* API Gateway Permissions
* Lambda Execution Role
* DynamoDB Access Control

---

# 📈 Benefits of Serverless

* No Server Management
* Automatic Scaling
* Pay-per-Request Pricing
* High Availability
* Reduced Operational Overhead

---

# 📚 Documentation

Additional documentation is available in the `documentation` folder.

* architecture.md
* deployment-guide.md

---

# 🔮 Future Enhancements

* Amazon CloudFront CDN
* Custom Domain using Route 53
* AWS WAF
* Amazon Cognito Authentication
* CI/CD using GitHub Actions
* Infrastructure as Code with Terraform

---

# 👨‍💻 Author

**Om Anil Ghule**

AWS & DevOps Enthusiast

GitHub: https://github.com/omghule14

---

# 📄 License

This project is licensed under the MIT License.
