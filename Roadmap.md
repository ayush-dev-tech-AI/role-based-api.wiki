# 🧠 Role-Based API – Development Roadmap

## 📌 Overview

This project is a Role-Based Access Control (RBAC) API built using Node.js, Express, and SQLite. It demonstrates authentication, authorization, and modular backend architecture.

---

## 🧩 Phase 1: Database Setup

### Objectives:

* Design relational schema
* Implement roles and users tables

### Tasks:

* Create `roles` table (admin, user)
* Create `users` table with foreign key `role_id`
* Add seed data for testing

### Files:

* `database/schema.sql`
* `config/db.js`

---

## ⚙️ Phase 2: Model Layer

### Objectives:

* Encapsulate all database queries

### Tasks:

* Move DB logic into `models/userModel.js`
* Implement:

  * createUser()
  * getUserByUsername()
  * searchUsers()
  * listRoles()

---

## 🔐 Phase 3: Authentication System

### Objectives:

* Secure login/register system

### Tasks:

* Implement password hashing (bcrypt)
* Generate JWT tokens
* Store user role in token payload

### Files:

* `controllers/authController.js`
* `utils/token.js`

---

## 🛡️ Phase 4: Middleware

### Objectives:

* Protect routes and enforce role-based access

### Tasks:

* Create `authMiddleware.js`

  * Verify JWT
* Create `roleMiddleware.js`

  * Restrict access by role

---

## 🎯 Phase 5: Controllers

### Objectives:

* Handle request-response logic

### Tasks:

* Auth Controller:

  * register()
  * login()
* User Controller:

  * getProfile()
  * searchUsers()
  * getAllUsers()

---

## 🚪 Phase 6: Routes

### Objectives:

* Define API endpoints

### Routes:

#### Auth:

* POST /auth/register
* POST /auth/login

#### User:

* GET /users/profile
* GET /users/search
* GET /users/all (admin only)

---

## 🔗 Phase 7: App Integration

### Tasks:

* Connect routes in `app.js`
* Setup Express server
* Add middleware globally

---

## 🧪 Phase 8: Testing

### Tools:

* Postman / Thunder Client

### Steps:

* Register user
* Login → get token
* Access protected routes using token

---

## 🚀 Phase 9: Enhancements

### Features:

* Pagination in search
* Role-based filtering
* Logging middleware
* Centralized error handling

---

## 🧠 Final Architecture

Client → Routes → Middleware → Controller → Service → Model → Database

---

## 👥 Team Roles

### Developer 1 (Architecture) : Ayush Bhatt

* DB setup
* Models
* Middleware
* JWT logic

### Developer 2 (Execution) : Aryan Gaur

* Controllers
* Routes
* Testing
* Error handling

---

## 🎯 Goal

To build a scalable, modular backend system demonstrating real-world API design and role-based access control.

