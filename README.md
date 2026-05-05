# 🥛 Namma Dairy Backend

A microservices-based backend system for a local dairy business selling paneer, ghee, and fresh milk products.
Built using **NestJS**, designed for real-world usage with WhatsApp ordering and a reward system.

---

## 🚀 Features

* 🔐 User Authentication (Register/Login)
* 🛒 Product Management (View/Add Products)
* 📦 Order Management
* 📲 WhatsApp Order Integration
* 🎁 Monthly Reward System (10 orders → voucher)
* ⚡ API Gateway for routing requests
* 🧩 Microservices architecture

---

## 🏗️ Architecture

```
Frontend (Next.js / React)
        ↓
API Gateway (NestJS)
        ↓
--------------------------------
| Auth Service                |
| Product Service             |
| Order Service               |
--------------------------------
        ↓
MongoDB
```

---

## 📦 Services

### 1. API Gateway

* Entry point for frontend
* Routes requests to microservices

### 2. Auth Service

* User registration
* User login

### 3. Product Service

* Add products
* Get product list

### 4. Order Service

* Create orders
* Store order data
* Trigger reward logic

---

## 🛠️ Tech Stack

* Backend: NestJS (Node.js)
* Database: MongoDB
* Communication: REST APIs
* Integration: WhatsApp (via URL redirect)

---

## ⚙️ Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/your-username/namma-dairy-backend.git
cd namma-dairy-backend
```

---

### 2. Install NestJS CLI

```bash
npm install -g @nestjs/cli
```

---

### 3. Install Dependencies (for each service)

```bash
cd auth-service
npm install

cd ../product-service
npm install

cd ../order-service
npm install

cd ../api-gateway
npm install
```

---

### 4. Start Services

Open multiple terminals:

```bash
cd api-gateway && npm run start
cd auth-service && npm run start
cd product-service && npm run start
cd order-service && npm run start
```

---

## 🔌 API Endpoints

### 🔐 Auth

```
POST /auth/register
POST /auth/login
```

---

### 🛒 Products

```
GET /products
POST /products
```

---

### 📦 Orders

```
POST /orders
GET /orders/:userId
```

---

## 📲 WhatsApp Integration

After placing an order, the frontend redirects to WhatsApp:

```
https://wa.me/<phone>?text=<encoded_message>
```

Example message:

```
Hi, I want to order:

Paneer - 1kg
Ghee - 500ml

Total: ₹400
```

---

## 🎁 Reward System

* Tracks number of orders per user per month
* If user places **10 orders in a month**:

  * Generates a voucher code
  * Sends reward message

---

## 📁 Project Structure

```
namma-dairy-backend/
│
├── api-gateway/
├── auth-service/
├── product-service/
├── order-service/
└── README.md
```

---

## 🧪 Testing Flow

1. Register user
2. Login user
3. Fetch products
4. Place order
5. Redirect to WhatsApp

---

## 🚧 Future Improvements

* 💳 Payment Gateway (Razorpay)
* 📊 Admin Dashboard
* 🔔 Notifications (SMS/WhatsApp API)
* 📦 Delivery tracking
* 🔐 JWT Authentication Security

---

## 💡 Business Value

This project is built for:

* Real local business usage
* Improving customer retention
* Simplifying order process using WhatsApp

---

## 👨‍💻 Author

Rajkumar A
Backend Developer (Node.js / NestJS)

---

## ⭐ Notes

* This is an MVP (Minimum Viable Product)
* Focused on real-world usage rather than overengineering
* Built with scalability in mind

---
