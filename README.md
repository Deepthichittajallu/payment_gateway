# 💳 Multi-Method Payment Gateway with Hosted Checkout

A **completely dockerized payment gateway application**, conceptually modeled after systems like **Stripe** and **Razorpay**.  
This project showcases **end-to-end payment handling**, **merchant onboarding**, and **hosted checkout integration**, built on a scalable and modular backend design.

---

## 📌 Project Summary

This system is designed to handle the complete lifecycle of digital payments, including:

- Merchant registration and authentication  
- Secure order creation and tracking  
- Support for multiple payment methods (UPI & Cards)  
- A hosted checkout interface for customers  
- A merchant-facing dashboard with transaction analytics  

The implementation emphasizes **robust backend APIs**, **payment verification**, **transaction state management**, and **frontend–backend coordination**.

---

## ✨ Key Capabilities

### 🔐 Merchant Module
- Secure login and authentication
- Access to API credentials
- View total number of transactions
- Track successful payments
- Compute payment success percentage
- Browse detailed transaction history

### 💰 Payment Processing
- UPI payments with proper VPA validation
- Card-based payment handling
- Order-driven payment workflow
- Transaction state management (success / failure)

### 🧾 Checkout Flow
- Dedicated hosted checkout page
- Simple and intuitive payment selection UI
- Secure linkage between orders and payments

---

## 🧱 Technology Stack

| Layer | Tools Used |
|------|-----------|
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Merchant Dashboard | HTML, CSS, JavaScript |
| Checkout Interface | HTML, CSS, JavaScript |
| Containerization | Docker, Docker Compose |

---

## 🐳 Containerized Setup

All components of the system are containerized and orchestrated using **Docker Compose**, allowing the entire application to be launched with a single command.

### 🔌 Services and Exposed Ports

| Service | Port |
|-------|------|
| Backend API | 8000 |
| Merchant Dashboard | 3000 |
| Checkout Page | 3001 |
| PostgreSQL Database | 5432 |

---

## 🗄️ Database Structure

The application relies on a relational **PostgreSQL** database consisting of the following tables:

- **Merchants**
- **Orders**
- **Payments**

### Schema Highlights
- Well-defined foreign key relationships
- Indexed fields for efficient querying
- Automatic timestamping for auditing
- Transaction-safe records for payment data

---

## 🧪 Preloaded Test Merchant

For ease of testing, a sample merchant account is automatically seeded when the system starts.

### 🔑 Merchant Dashboard Access
- URL: http://localhost:3000/login.html  
- Email: test@example.com  
- Password: any value  

---

## ▶️ How to Run the Application

### Requirements
- Docker  
- Docker Compose  

### Launch All Services
```bash
docker-compose up --build