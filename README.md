Serverless Student Web App on AWS (HTML + JS + S3 + API Gateway + Lambda + DynamoDB + CloudFront)
This repository contains a small full‑stack serverless web application for managing student records.

Frontend: Static website built with HTML, CSS, and vanilla JavaScript (index.html, scripts.js).

Backend: AWS services — S3 for static hosting, API Gateway + Lambda (Python) for the API, DynamoDB for data storage, and optional CloudFront for CDN.

Project Overview
The app provides a simple UI to insert new students and fetch the list of students from a DynamoDB table.
Static files are hosted on S3, while all dynamic operations (create/read students) are handled by Lambda functions behind API Gateway.

Architecture
S3: Hosts index.html, scripts.js, and other static assets as a static website.

CloudFront (optional): Serves the S3 website globally over HTTPS.

API Gateway: Exposes REST endpoints like /students (GET) and /students (POST).

AWS Lambda:

getStudents.py – returns all students from DynamoDB.

insertStudentData.py – inserts a new student record into DynamoDB.

DynamoDB: Stores student data in a table (for example, Students).

Features
Static frontend with HTML and vanilla JavaScript (no React).

Serverless backend with API Gateway + Lambda (Python).

DynamoDB table for persistent storage of student records.

No server management; fully managed AWS services.

Easy to extend with more Lambda functions and API routes.

Tech Stack
Frontend: HTML, CSS, JavaScript (scripts.js).

Backend: AWS API Gateway, AWS Lambda (Python: getStudents.py, insertStudentData.py).

Database: Amazon DynamoDB.

Hosting/CDN: Amazon S3 (static website hosting) + optional Amazon CloudFront.

Infrastructure: AWS serverless services.

Setup & Deployment (High Level)
Frontend

Edit index.html and scripts.js as needed.

Upload index.html, scripts.js, and any assets to an S3 bucket with static website hosting enabled (index document: index.html, error document: index.html).

Backend

Create a DynamoDB table for students.

Create two Lambda functions using getStudents.py and insertStudentData.py.

Create API Gateway methods and integrate them with the Lambdas.

Enable CORS on the API methods and deploy the API.

Connect Frontend and Backend

In scripts.js, set the API base URL to the deployed API Gateway endpoint.

Re‑upload updated scripts.js to S3 and test the app via the S3 website URL or CloudFront distribution.

Author
Author: mehulogale
