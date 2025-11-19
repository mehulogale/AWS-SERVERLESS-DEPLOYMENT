Serverless Web Application on AWS (React + S3 + API Gateway + Lambda + DynamoDB + CloudFront)

Based on the tutorial video at https://youtu.be/pK52mfm69i0?si=Y6fDUS0gyLAw9eY_

This repository contains a full-stack serverless web application:

Frontend: React single-page application (SPA)

Backend: AWS services — S3 for hosting, API Gateway + Lambda for backend API, DynamoDB for data storage, CloudFront for CDN.

🎯 Project Overview

The goal is to build a modern web application using AWS’s serverless stack. The deployment includes:

Hosting static frontend via Amazon S3

Exposing backend REST endpoints via AWS API Gateway

Business logic executed via AWS Lambda

Persistent storage with Amazon DynamoDB

Global delivery using Amazon CloudFront

By following the referenced tutorial, you’ll have a fully functional, highly-scalable, cost-efficient web app without managing servers.

🏗 Architecture
React App → Build → S3 Bucket (Static Hosting)
                ↓
      CloudFront Distribution → Edge Delivery
                ↓
     API Gateway → Lambda Functions → DynamoDB

✅ Features

React frontend served statically and globally distributed

Secure, scalable backend endpoints

Serverless functions handle business logic

No server maintenance required

Easy to extend (add more Lambda endpoints, tables)

Custom domain + HTTPS support via CloudFront (optional)

🔧 Tech Stack

Frontend: React.js

Backend: AWS API Gateway, AWS Lambda

Database: DynamoDB

Hosting/CDN: S3 + CloudFront

Infrastructure: AWS Serverless

🛠 Setup & Deployment
1. Frontend (React)
# In frontend folder
npm install
npm run build


Upload the contents of the build/ folder to your S3 bucket.

2. S3 Static Website Hosting

Create an S3 bucket

Enable Static website hosting

Index document: index.html

Error document: index.html (supports SPA routing)

Set bucket policy to allow public -read access:

{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
  }]
}

3. CloudFront Distribution (optional but recommended)

Create a CloudFront distribution pointing to your S3 bucket (or origin)

Use HTTPS and enable caching for faster global delivery

4. Backend: API Gateway + Lambda + DynamoDB

Create DynamoDB table(s) to store your data

Author your Lambda functions (Node.js, Python, or other)

Create API Gateway endpoints (methods) integrated with Lambda

Deploy the API (stage: prod or dev)

Update your React app’s config to call the API endpoints

5. Connect Frontend and Backend

In your React app, set the API base URL (from API Gateway)

Build and deploy again if you changed the backend URL

Test via the CloudFront or S3 website URL

🖼 Screenshots

(Add here screenshots of UI, AWS console setup, architecture diagram)

📝 Folder Structure (example)
/frontend
  /public
  /src
  package.json
  ...
/backend
  /lambdas
    getItems.js
    createItem.js
  /infrastructure
    template.yaml  # (if using AWS SAM or CloudFormation)
README.md

⚠️ Notes & Tips

Ensure your S3 bucket’s region matches or is configured correctly with CloudFront.

Make sure all API endpoints support CORS if frontend and backend are on different domains.

Use environment variables in React build to switch between dev/prod API URLs.

Monitor costs (Lambda invocations, DynamoDB read/write units, CloudFront data transfer) when scaling.

Secure your backend endpoints if needed (e.g., via API keys, AWS IAM, Cognito).

📈 What You’ll Learn

How to build and deploy a serverless architecture on AWS

How to host a React SPA on S3 + CloudFront

How to integrate React frontend with AWS API Gateway + Lambda

Data storage with DynamoDB

Best practices for modern, scalable static web applications

🔗 Useful Links

Video Tutorial: Deploying Serverless Web Application on AWS: S3, API Gateway, Lambda, DynamoDB, and CloudFront

AWS S3 Static Website Hosting Documentation

AWS Lambda Getting Started

API Gateway Documentation

DynamoDB Developer Guide

🎉 Conclusion

By following this project and the tutorial, you’ll have a robust, fully-serverless web application ready for production use. It’s an excellent portfolio piece — especially for a B.Tech student aiming for roles involving web/cloud technologies.

Author : mehulogale
