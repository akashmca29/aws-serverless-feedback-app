# aws-serverless-feedback-app
Serverless AWS project using S3 static website hosting, API Gateway, Lambda, DynamoDB, CloudWatch, and IAM.

# AWS Serverless Feedback Application

---
aws-serverless-feedback-app/
│
├── README.md
├── architecture-diagram.png
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── lambda/
│   └── lambda-function.py
├── screenshots/
│   ├── s3.png
│   ├── api-gateway.png
│   ├── lambda.png
│   ├── dynamodb.png
│   ├── cloudfront.png
│   ├── route53.png
│   ├── sns.png
│   └── cloudwatch.png
├── deployment-steps.md
├── interview-questions.md
├── resume-points.md
├── security.md
└── cost-estimation.md

## Project Flow

1. User opens the static website hosted in S3.
2. CloudFront improves speed and caching.
3. Route 53 provides custom domain.
4. API Gateway receives API requests.
5. Lambda processes the request.
6. DynamoDB stores feedback data.
7. CloudWatch monitors logs.
8. SNS sends alert emails.

---

## AWS Services Used

- Amazon S3
- CloudFront
- Route 53
- API Gateway
- AWS Lambda
- DynamoDB
- CloudWatch
- SNS

---

## Features

- Serverless Architecture
- No EC2 Required
- Static Website Hosting
- REST API Backend
- NoSQL Database
- Monitoring and Alerts
- Custom Domain
- CDN Performance

---

