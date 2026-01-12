# Patient Management System – Microservices Architecture

A distributed **Patient Management System** built using **Java and Spring Boot**, following a **microservices architecture**.  
The system demonstrates real-world backend patterns including **gRPC communication**, **Kafka event streaming**, **JWT authentication**, **API Gateway routing**, **Dockerized services**, and **AWS-style infrastructure using LocalStack and CloudFormation**.

---

## 🧱 Architecture Overview

The system consists of the following microservices:

- **Patient Service**
  - Manages patient CRUD operations
  - Publishes patient events to Kafka
  - Communicates with Billing Service via gRPC

- **Billing Service**
  - Provides gRPC endpoints for billing account creation
  - Exposes both HTTP and gRPC ports

- **Analytics Service**
  - Consumes Kafka events
  - Processes patient activity for analytics

- **Auth Service**
  - Handles user authentication
  - Issues and validates JWT tokens
  - Backed by a relational database

- **API Gateway**
  - Central entry point for clients
  - Routes requests to internal services
  - Enforces JWT-based authentication

---

## 🛠️ Tech Stack

- **Language:** Java  
- **Frameworks:** Spring Boot, Spring Security  
- **Inter-Service Communication:** gRPC  
- **Messaging:** Apache Kafka  
- **Authentication:** JWT  
- **API Gateway:** Spring Cloud Gateway  
- **Databases:** PostgreSQL  
- **Containerization:** Docker, Docker Compose  
- **Cloud (Local):** AWS LocalStack  
- **Infrastructure as Code:** AWS CDK (CloudFormation)  
- **Testing:** Integration tests (REST & gRPC)

---

## 📦 Project Structure

patient-management/
│
├── patient-service/
├── billing-service/
├── analytics-service/
├── auth-service/
├── api-gateway/
│
├── infrastructure/ # AWS CDK + CloudFormation (LocalStack)
├── integration-tests/
├── docker-compose.yml
└── README.md


---

## 🚀 Running Locally (Docker)

### 1. Build Docker images
From each service directory:
```bash

docker build -t <service-name> .
### 2. Start all services
From the root directory:

bash
Copy code
docker-compose up
☁️ Local AWS Infrastructure (LocalStack)
AWS services are emulated locally using LocalStack

Infrastructure is defined using AWS CDK

CDK synthesizes CloudFormation templates for:

VPC

RDS

MSK (Kafka)

ECS (Fargate)

Application Load Balancer

Deploy using:

bash
Copy code
cd infrastructure
./localstack-deploy.sh
Note: Some AWS services have partial support in LocalStack.
The focus of this project is architecture, infrastructure design, and service orchestration, not production deployment.

🔐 Security
JWT-based authentication

Token validation enforced at API Gateway

Secure inter-service access

🧪 Testing
REST API tests using HTTP request files

Integration tests for authentication and patient flows

gRPC communication tested between services

🎯 Key Learnings
Designing and implementing microservices

gRPC vs REST communication

Event-driven architecture using Kafka

Securing microservices with JWT

Container orchestration using Docker

AWS infrastructure modeling using CDK & CloudFormation

Local cloud simulation using LocalStack

📌 Disclaimer
This project was built for learning and architectural understanding.
LocalStack was used to simulate AWS services locally and may not fully replicate production AWS behavior.
