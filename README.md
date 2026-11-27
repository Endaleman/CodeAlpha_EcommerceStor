# E-Commerce Store

A full-stack E-Commerce web application developed as part of the **CodeAlpha Full Stack Development Internship**.

The platform supports three user roles — **Owner, Admin, and Customer** — with role-based access and responsibilities. It provides product management, shopping cart functionality, order processing, and online payment integration using Chapa.

## User Roles and Access

The application has three main roles:

### 1. Owner
The Owner has the highest level of access to the platform.

- Oversees the overall e-commerce system.
- Manages administrative access.
- Has authority over platform management.
- Supervises store operations.

### 2. Admin
The Admin is responsible for day-to-day store management.

- Manages products and inventory.
- Handles customer orders.
- Oversees product and store operations.
- Performs administrative tasks according to assigned permissions.

### 3. Customer
Customers use the platform to shop online.

- Browse available products.
- Register and log in.
- Add products to the shopping cart.
- Manage cart quantities.
- Place orders.
- Make payments through Chapa.
- Access their order information.

## Main Features

- Three-role access system: Owner, Admin, and Customer.
- User authentication and authorization.
- Secure password hashing.
- Product management.
- Shopping cart functionality.
- Order management.
- Inventory management.
- Chapa payment gateway integration.
- Payment initialization and verification.
- Docker-based application environment.

## Technology Stack

**Frontend**
- HTML5
- CSS3
- JavaScript

**Backend**
- Node.js
- Express.js
- REST API
- JWT
- bcryptjs
- Multer

**Database**
- MySQL 8.4
- mysql2

**Payment Integration**
- Chapa Payment Gateway

**DevOps**
- Docker
- Docker Compose
- Nginx
- Git and GitHub

## Project Structure

```text
CodeAlpha_EcommerceStore/
│
├── backend/
│   ├── node_modules/
│   ├── db.js
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   ├── server.js
│   └── test-db.js
│
├── database/
│   └── init.sql
│
├── frontend/
│   ├── admin.css
│   ├── admin.html
│   ├── admin.js
│   ├── app.js
│   ├── default.conf
│   ├── index.html
│   └── style.css
│
├── .env
├── docker-compose.yml
├── .gitignore
└── README.md
```

## Application Architecture

The application uses a frontend, backend, and database architecture.

- **Frontend:** Provides the customer and administrative interfaces.
- **Backend:** Handles business logic, authentication, authorization, products, orders, and payment operations.
- **Database:** Stores application data, including users, products, and orders.
- **Nginx:** Serves the frontend.
- **Docker Compose:** Runs the application services together.

## Getting Started

### Prerequisites

- Git
- Docker Desktop
- Node.js (for local development)

### 1. Clone the Repository

```bash
git clone https://github.com/Endaleman/CodeAlpha_EcommerceStore.git

cd CodeAlpha_EcommerceStore
```

### 2. Configure Environment Variables

Create a `.env` file using the provided `.env.example` file:

```powershell
Copy-Item .env.example .env
```

Configure the required database credentials, JWT secret, and Chapa test API credentials.

**Security:** Never upload your real `.env` file, passwords, JWT secrets, or payment API keys to GitHub.

### 3. Start the Application

Build and run the Docker services:

```bash
docker compose up --build -d
```

Check the running containers:

```bash
docker compose ps
```

### 4. Access the Application

Frontend:

```text
http://localhost:8080
```

Backend API:

```text
http://localhost:3000
```

MySQL host port:

```text
3307
```

## Chapa Payment Integration

The application integrates the Chapa payment gateway to support online payments.

Payment workflow:

1. Customer places an order.
2. Backend initializes a payment request.
3. Customer proceeds to the Chapa checkout page.
4. Chapa processes the payment.
5. Backend verifies the transaction using its transaction reference.
6. The application updates the payment and order status according to the verification result.

## Security

The application uses security practices such as:

- Password hashing.
- JWT-based authentication.
- Role-based authorization.
- Protected backend routes.
- Environment variables for sensitive credentials.
- Server-side validation.
- Payment transaction verification.

## Learning Outcomes

This project provided practical experience in:

- Developing a full-stack e-commerce application.
- Implementing multi-role authentication and authorization.
- Building RESTful APIs with Node.js and Express.
- Connecting MySQL with a backend application.
- Managing products, inventory, carts, and orders.
- Integrating a third-party payment gateway.
- Using Docker and Docker Compose.
- Configuring Nginx for frontend delivery.
- Testing and debugging application workflows.

## Author

**Endale Gezhagn**

- GitHub: https://github.com/Endaleman
- LinkedIn: https://www.linkedin.com/in/endale-gezhagn-988a1a426

## Acknowledgment

Developed as part of the **CodeAlpha Full Stack Development Internship**.
