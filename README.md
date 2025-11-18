# AWS Serverless Deployment – README

This project demonstrates a fully serverless architecture using AWS services such as CloudFront, S3, API Gateway, Lambda, and DynamoDB. The application supports **GET** and **POST** API operations.

---

## 🚀 Architecture Flow

**User → CloudFront → S3 (Frontend) → API Gateway → Lambda → DynamoDB**

---

## 📁 Project Structure

```
AWS-SERVERLESS-DEPLOYMENT/
│
├── frontend/        # React build files (dist folder)
├── lambda/          # Lambda function code
├── templates/       # CloudFormation or IaC templates (optional)
└── README.md        # Project documentation
```

---

## 🏗️ AWS Services Used

### **1. Amazon S3**

* Hosts the React frontend.
* All static assets delivered from S3 via CloudFront.

### **2. Amazon CloudFront**

* Global CDN for caching and fast delivery.
* Distributes the S3 website and acts as entry point for users.

### **3. Amazon API Gateway**

* Exposes REST API endpoints (`GET`, `POST`).
* Forwards requests to Lambda.

### **4. AWS Lambda**

* Backend code to handle business logic.
* Interacts with DynamoDB for read/write operations.

### **5. Amazon DynamoDB**

* NoSQL database used to store application data.

---

## 🧪 API Endpoints

### **POST /create**

Creates a new record inside DynamoDB.

### **GET /items**

Fetches list of records from DynamoDB.

---

## 🛠️ Lambda Function (Example)

```javascript
const AWS = require("aws-sdk");
const db = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
  if (event.httpMethod === "POST") {
    const body = JSON.parse(event.body);
    await db.put({ TableName: "YourTable", Item: body }).promise();
    return { statusCode: 200, body: JSON.stringify({ message: "Item created" }) };
  }

  if (event.httpMethod === "GET") {
    const data = await db.scan({ TableName: "YourTable" }).promise();
    return { statusCode: 200, body: JSON.stringify(data.Items) };
  }
};
```

---

## 📦 Deployment Steps

### **1. Build Frontend**

```
npm run build
```

Upload the **dist** folder to S3.

### **2. Configure S3 Bucket**

* Enable static website hosting
* Allow public access or use OAC with CloudFront

### **3. Create CloudFront Distribution**

* Origin: S3 bucket
* Default root object: `index.html`

### **4. Create DynamoDB Table**

* Hash Key: `id` (string)

### **5. Deploy Lambda Function**

* Runtime: Node.js
* Add basic execution role with DynamoDB access

### **6. Create API Gateway**

* Create resource `/create` → POST → Integrate with Lambda
* Create resource `/items` → GET → Integrate with Lambda
* Enable CORS

---

## 🌍 Environment Variables

```
DYNAMO_TABLE_NAME=YourTable
```

---

## ✔️ Features

* Fully serverless
* Scalable and cost‑efficient
* Fast global delivery via CloudFront
* Secure backend using API Gateway + Lambda

---

## 📜 License

This project is open-source and free to use.

---

## 👨‍💻 Author

Mehul Ogale
