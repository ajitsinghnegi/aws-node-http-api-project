# Serverless HTTP API with Node.js & DynamoDB (KaamKaro)

A serverless RESTful API built on AWS using **Serverless Framework v4**, **AWS Lambda**, **Amazon API Gateway (v2)**, and **Amazon DynamoDB**.

---

## 🛠 Architecture & Tech Stack

* **Runtime:** Node.js 20.x
* **Compute:** AWS Lambda
* **API Gateway:** HTTP API (`ap-south-1` Asia Pacific - Mumbai)
* **Database:** Amazon DynamoDB (`KaamKaro` table)
* **Infrastructure as Code:** Serverless Framework

---

## 🚀 API Endpoints

Base URL: `https://rbim7x9397.execute-api.ap-south-1.amazonaws.com`

| Method | Endpoint | Description | Sample Request Payload |
| :--- | :--- | :--- | :--- |
| **`POST`** | `/kaam` | Create a new task (`kaamBharo`) | `{"task": "Learn AWS", "completed": false}` |
| **`GET`** | `/kaam` | Fetch all tasks (`kaamDikhao`) | *None* |
| **`PUT`** | `/kaam/{id}` | Update task details (`kaamKhatamKaro`) | `{"kaam": "Updated task", "completed": true}` |
| **`DELETE`** | `/kaam/{id}` | Delete a task | Path parameter: `{id}` |

---

## ⚡ How to Test via `curl`

### 1. Create a Task (`POST`)
```bash
curl -X POST [https://rbim7x9397.execute-api.ap-south-1.amazonaws.com/kaam](https://rbim7x9397.execute-api.ap-south-1.amazonaws.com/kaam) \
  -H "Content-Type: application/json" \
  -d '{"task": "Setup Serverless Architecture", "completed": false}'

To learn more about the capabilities of `serverless-offline`, please refer to its [GitHub repository](https://github.com/dherault/serverless-offline).
