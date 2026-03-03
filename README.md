# Car Rental Application 

A full-stack car rental platform built using a modular microservices architecture that separates authentication, car management, booking, and payment responsibilities.
 
---

## 📌 Project Overview

This application enables customers to browse available vehicles, create bookings, and complete secure online payments.  
The backend is structured into independent microservices with clear service boundaries and centralized routing through an API Gateway.

The system focuses on clean API design, secure authentication, and scalable backend structure.

---

## 🏗 Architecture

The project consists of the following microservices:

- **Auth Service** – Handles user registration, login, JWT generation, and email OTP verification.
- **Car Service** – Manages car inventory, details, and availability.
- **Booking Service** – Handles booking workflows and validation.
- **Payment Service** – Integrates Razorpay for secure online payments.
- **API Gateway** – Centralized routing and request forwarding to internal services.

---

## 🔧 Architectural Highlights

- Modular microservices architecture
- Clear separation of responsibilities between services
- Role-based authentication using JWT
- Email OTP verification for enhanced security
- Centralized routing using API Gateway
- RESTful API design with proper request validation
- Clean service-to-service communication

---

## 🛠 Tech Stack

### Backend
- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- RESTful APIs
- Microservices Architecture

### Security
- JWT Authentication
- Email OTP Verification

### Database
- MySQL

### Payment Integration
- Razorpay (Test Mode)

### Frontend
- React.js
- Tailwind CSS

---

## 🚀 Key Features

- Secure role-based authentication (Admin & Customer)
- JWT token-based session management
- Email OTP verification during authentication
- Car inventory management
- Booking workflow with validation logic
- Online payment processing using Razorpay
- Responsive user interface
- Clean backend service modularization

---

## 🔄 High-Level Workflow

1. User registers or logs in via Auth Service.
2. JWT token generated and used for secure API access.
3. Admin manages car inventory through Car Service.
4. Customer selects car and creates booking.
5. Booking Service validates and processes request.
6. Payment Service integrates Razorpay for transaction handling.
7. Confirmation returned through API Gateway.

---

## ▶️ How to Run the Project

Ensure the following services are running:

1. Start Auth Service
2. Start Car Service
3. Start Booking Service
4. Start Payment Service
5. Start API Gateway
6. Ensure MySQL is running
7. Run the React frontend application

---

## 📈 Future Improvements

- Add centralized logging
- Implement caching layer (Redis)
- Add booking history analytics
- Containerize services using Docker

---

## 👩‍💻 Developed By

Ragini Ajetrao  
CDAC PG-DAC  
Full Stack & Backend Developer
