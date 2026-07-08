<p align="center">
  <a href="http://nestjs.com/" target="blank">
    <img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" />
  </a>
</p>

# Enterprise Core API

<p align="center">
Enterprise Core API is a modular backend platform built with <strong>NestJS</strong> following an event-driven architecture. It provides a scalable, maintainable foundation for enterprise applications by combining modular design, asynchronous messaging, multiple database providers, authentication, and cloud-ready deployment.
</p>

<a href="https://www.npmjs.com/package/@nestjs/core" target="_blank"><img src="https://img.shields.io/npm/v/@nestjs/core.svg" alt="NPM Version" /></a>
<a href="https://www.npmjs.com/package/@nestjs/core" target="_blank"><img src="https://img.shields.io/npm/l/@nestjs/core.svg" alt="License" /></a>
<a href="https://circleci.com/gh/nestjs/nest" target="_blank"><img src="https://img.shields.io/circleci/build/github/nestjs/nest/master" alt="CircleCI" /></a>

![Visitors](https://img.shields.io/badge/visitors-null_total-brightgreen)
![Clones](https://img.shields.io/badge/clones-null_total_null_unique-blue)

---

# 🌍 Project Overview

Enterprise Core API demonstrates a **modular monolith architecture** built around **event-driven communication** and modern backend engineering practices.

The project is designed as a scalable foundation for enterprise business applications where modularity, maintainability, and extensibility are essential. It supports multiple database providers, asynchronous event processing, authentication, and containerized deployment while remaining flexible enough to evolve into a microservices architecture when required.

The platform leverages:

- NestJS
- TypeScript
- PostgreSQL
- MySQL
- SQLite
- Redis
- Kafka
- Docker
- JWT Authentication

making it suitable for cloud-native environments and enterprise deployments.

---

# 🔹 Project Structure

```text
├── Dockerfile
├── docker-compose.*.yml
├── src
│   ├── common
│   ├── config
│   ├── core
│   ├── infra
│   ├── modules
│   │   ├── auth
│   │   ├── notifications
│   │   ├── product
│   │   └── user
│   └── main.ts
└── test
```

---

# 🏛 Architecture

The project follows a layered architecture designed for scalability and maintainability.

### Interface Layer

REST Controllers exposing APIs.

### Application Layer

DTOs, Services, Use Cases and Facades.

### Domain Layer

Business Rules, Entities, Value Objects and Interfaces.

### Infrastructure Layer

Repositories, Event Bus, Database Providers, Factories and External Integrations.

---

# 📦 Modules

## Authentication

- JWT Authentication
- Login
- Authorization

## User

- Registration
- User Management
- Profile Updates

## Product

- Product CRUD
- Product Management

## Notifications

- Domain Events
- Email Providers
- Provider Factory

---

# ✨ Features

- Modular Monolith Architecture
- Event-Driven Communication
- Factory Pattern
- Database Provider Factory
- Event Bus Provider Factory
- Kafka Integration
- Redis Integration
- JWT Authentication
- Docker Ready
- Kubernetes Ready
- Scalable Folder Structure
- Production Ready

---

# ⚖ Design Principles

- SOLID Principles
- Clean Architecture
- Separation of Concerns
- Dependency Injection
- Domain Driven Design Concepts
- Modular Development
- High Maintainability
- Testability
- Scalability

---

# 💡 Suitable For

- Enterprise APIs
- SaaS Platforms
- Internal Business Systems
- ERP Solutions
- Inventory Platforms
- Financial Services
- Event Driven Systems
- Cloud Native Applications

---

# ⚡ Quick Start

Clone the repository

```bash
git clone https://github.com/iglicoding/enterprise-core-api.git

cd enterprise-core-api
```

Install dependencies

```bash
npm install
```

Copy environment variables

```bash
cp .env.example .env
```

---

# 🚀 Running the Application

Development

```bash
npm run start
```

Watch Mode

```bash
npm run start:dev
```

Production

```bash
npm run start:prod
```

---

# 🐳 Docker

SQLite

```bash
docker-compose -f docker-compose.sqlite.redis.yml up

docker-compose -f docker-compose.sqlite.redis.yml up --build
```

PostgreSQL

```bash
docker-compose -f docker-compose.postgresql.redis.yml up

docker-compose -f docker-compose.postgresql.redis.yml up --build
```

---

# 🧪 Testing

Unit Tests

```bash
npm run test
```

E2E Tests

```bash
npm run test:e2e
```

Coverage

```bash
npm run test:cov
```

---

# 📜 Logging

Application logs are automatically stored inside the **logs/** directory using daily log rotation.

---

# 🚀 Deployment

The application is designed to be deployed on modern cloud environments using Docker containers.

Supported deployment targets include:

- Docker
- Docker Compose
- Kubernetes
- AWS
- Azure
- Google Cloud

---

# 🛠 Technologies

## Backend

- NestJS
- Node.js
- TypeScript

## Databases

- PostgreSQL
- MySQL
- SQLite

## Messaging

- Kafka
- Redis

## Security

- JWT Authentication
- Guards
- Middleware

## DevOps

- Docker
- Docker Compose
- CI/CD Ready

## Testing

- Jest
- Supertest

---

# 📚 Resources

Useful documentation:

- NestJS Documentation
- NestJS Devtools
- Docker Documentation
- PostgreSQL Documentation
- Redis Documentation
- Kafka Documentation

---

# 👨‍💻 Author

## Igli Boci

Senior Full-Stack Engineer

Experienced in designing scalable backend platforms, enterprise applications, distributed systems, and cloud-native solutions using NestJS, Node.js, TypeScript, PostgreSQL, Redis, Docker, AWS, and modern software architecture.

**GitHub**

https://github.com/iglicoding

**LinkedIn**

https://linkedin.com/in/iglicoding

---

# 📄 License

This project is licensed under the MIT License.

---

⭐ If you find this project useful, feel free to star the repository.
