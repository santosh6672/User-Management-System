# Spring Boot User Management & Authorization System

## Project Overview

This project is a **User Management and Authorization System** built using **Spring Boot**.
It provides secure authentication, role-based authorization, and user management APIs.

The system allows administrators to manage users and roles while ensuring secure access using **JWT authentication** and **Spring Security**.

The application is designed following **enterprise backend architecture practices** including layered structure, REST APIs, Docker deployment, and API documentation.

---

# System Architecture

The project follows a **layered architecture** commonly used in enterprise applications:

```
Controller Layer
↓
Service Layer
↓
Repository Layer
↓
Database
```

### Components

**Controller**
Handles REST API requests.

**Service**
Contains business logic.

**Repository**
Handles database interaction.

**Configuration**
Security, Redis, Swagger, and Web configuration.

---

# Technologies Used

### Backend

* Java
* Spring Boot
* Spring Security

### Database

* MongoDB

### Caching

* Redis

### API Documentation

* Swagger / OpenAPI

### DevOps

* Docker
* Docker Compose
* Maven

---

# Features

### Authentication

* Secure login
* JWT token generation
* Token-based authentication

### Authorization

* Role Based Access Control (RBAC)
* Protected endpoints

### User Management

* Create user
* Update user
* Delete user
* List users

### Security

* Password encryption
* Authentication filters
* Custom security configuration

### API Documentation

Interactive API documentation using Swagger UI.

### Deployment

* Docker container support
* Docker Compose configuration

---

# Project Structure

```
src/main/java/com/tericcabrel/authorization

configs/
    Security configuration
    Swagger configuration
    Redis configuration

controller/
    REST API endpoints

service/
    Business logic

repository/
    Database operations

models/
    User and Role entities

boostrap/
    Data initialization
```

---

# API Endpoints

### Authentication

```
POST /api/auth/login
POST /api/auth/register
```

### User Management

```
GET /api/users
GET /api/users/{id}
POST /api/users
PUT /api/users/{id}
DELETE /api/users/{id}
```

---

# Installation Guide

## 1 Clone Repository

```
git clone https://github.com/santosh6672/User-Management-System.git
```

```
cd User-Management-System
```

---

## 2 Build Project

```
./mvnw clean install
```

or

```
mvn clean install
```

---

## 3 Run Application

```
./mvnw spring-boot:run
```

Application runs at:

```
http://localhost:8080
```

---

# Docker Deployment

Build Docker container:

```
docker build -t user-management .
```

Run container:

```
docker-compose up
```

---

# API Documentation

Swagger UI is available at:

```
http://localhost:8080/swagger-ui.html
```

This interface allows testing of all APIs directly from the browser.

---

# Security Implementation

The system implements security using:

* Spring Security
* JWT authentication
* Authentication filters
* Role-based access control

Passwords are encrypted before storing in the database.

---

# Future Improvements

* Email verification system
* Password reset functionality
* Admin dashboard UI
* Audit logs
* OAuth login (Google / GitHub)

---

# Author

Santosh Kuruventi

B.Tech – Computer Science & Engineering (AI & ML)

Skills:

* Java
* Spring Boot
* Python
* Machine Learning
* SQL
* Backend Development
