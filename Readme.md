Medicare Lanka – AI-Enabled Telemedicine & Appointment Platform
📌 Project Introduction

Medicare Lanka is a distributed, microservices-based healthcare platform designed to modernize digital medical services in Sri Lanka.

This repository contains a marks-aligned, runnable microservices skeleton demonstrating:

Microservices separation (independent deployables)
API Gateway pattern
Service Discovery (Eureka)
JWT auth + basic RBAC (enforced at Gateway)
Async event-driven messaging (RabbitMQ)
Per-service data ownership (PostgreSQL per service)
Professional documentation, Swagger/OpenAPI, and tests

Note: The full product scope in requirements.md (telemedicine, AI symptom checker, etc.) is included as architecture and extensible placeholders. The runnable implementation focuses on core DS patterns + primary workflows (Auth + Doctor verification + Appointment + Payments + Notifications).

Admin workflows implemented in UI (marker-friendly):

Doctor verification (approve/reject)
User management (list/search registered accounts)
Appointment management (admin can view/cancel appointments)
Platform status checks
✅ Implemented Services (runnable)
Service	Port	Purpose
service-discovery	8761	Eureka server for service registration
api-gateway	8090	Entry point, routing, JWT validation + RBAC
auth-service	8081	Register/login, issues JWT
patient-service	8086	Patient profile + medical reports
appointment-service	8082	Appointment CRUD, publishes RabbitMQ events
notification-service	8083	Handles email/SMS notifications
doctor-service	8084	Doctor onboarding + admin verification
payment-service	8085	Payment handling (PayHere + Stripe)
⚙️ Tech Stack
Java (Java 17 → designed for Java 21)
Spring Boot, Spring Cloud (Gateway, Eureka)
Spring Security (BCrypt password hashing)
JWT (jjwt)
RabbitMQ (Spring AMQP)
PostgreSQL (Spring Data JPA)
OpenAPI/Swagger (springdoc)
Docker Compose + Kubernetes
🧠 Architecture

Medicare Lanka follows a microservices architecture where each service:

Runs independently
Has its own database
Communicates via REST + RabbitMQ events
🚀 How to Run (Local)
Option 1 (Recommended): Docker Compose
docker compose up -d --build

Key URLs:

Frontend UI: http://localhost:5173
Eureka: http://localhost:8761
API Gateway: http://localhost:8090
Swagger: http://localhost:8090/swagger
RabbitMQ UI: http://localhost:15672

Stop:

docker compose down
🧪 Workflow (End-to-End)

System flow:

User Registration (Admin / Doctor / Patient)
Doctor submits profile
Admin approves doctor
Patient books appointment
Payment is processed
Appointment becomes CONFIRMED
Notifications are triggered
🔎 API Documentation
Gateway Swagger UI: http://localhost:8090/swagger
Auth Service: http://localhost:8081/swagger-ui/index.html
☸️ Kubernetes Support

Includes:

Deployments
Services
ConfigMaps
Secrets
Ingress
📦 Project Structure
api-gateway/
auth-service/
appointment-service/
doctor-service/
payment-service/
notification-service/
service-discovery/
docker-compose.yml
k8s/
docs/
🎯 Key Features
Microservices Architecture ✅
API Gateway + Eureka ✅
JWT Authentication + RBAC ✅
Event-driven Communication (RabbitMQ) ✅
PostgreSQL per Service ✅
Docker + Kubernetes Ready ✅
Swagger Documentation ✅
🔮 Future Enhancements
Telemedicine (video consultations)
AI Symptom Checker
Prescription Service
Real Email/SMS Integration
Notification Logging & Audit Trail
🌐 Deployment (VPS)
docker compose up -d --build

Add:

Reverse proxy (Nginx)
Domain + SSL
🛠️ Troubleshooting
Ensure Docker Desktop is running
Restart Docker if build fails
Avoid forced rebuilds if unstable
