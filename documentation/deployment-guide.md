# Deployment Guide

## Prerequisites

- AWS Account
- IAM User
- AWS CLI (optional)

## Deployment Steps

1. Create an Amazon S3 bucket and enable Static Website Hosting.
2. Upload frontend assets (HTML, CSS, JavaScript).
3. Create a DynamoDB table.
4. Create a Lambda function with the required business logic.
5. Configure API Gateway and integrate it with the Lambda function.
6. Enable CORS if the frontend accesses the API.
7. Update the frontend with the API Gateway endpoint.
8. Test the application and verify data storage in DynamoDB.