# ToDo Application – Architecture and Design Decisions

### Linked Repositories:
* [Frontend](https://github.com/nanawally/todo-ui)
* [Authentication microservice](https://github.com/nanawally/Auth-microservice)
* [ToDo microservice](https://github.com/nanawally/ToDo-microservice)
* [Email microservice](https://github.com/nanawally/Email-microservice)

## General Architectural Overview
Our system consists of three independent backend microservices and a frontend:

### Frontend (Next.js)
Communicates with backend services via REST (credentials included).

### Authentication Microservice (Spring Boot + Spring Security + PostgreSQL)
Handles user registration, login/logout, JWT generation (authentication), user roles(authorization).

### ToDo Microservice (Spring Boot + PostgreSQL)
Manages tasks, deleted tasks, and tags.

### Email Microservice (Spring Boot + RabbitMQ Listener)
Sends emails triggered by domain events published to RabbitMQ.

## Frontend Architecture Decisions
We decided not to use the route.ts functionality of Next.js.

**Reasons:**
* We already handle all auth logic in the backend
* The frontend acts only as a client

Instead, we use service modules. Each frontend “service” corresponds to a backend controller:
* taskservice.ts
* deletedTaskService.ts
* adminService.ts

**Benefits:**
* Centralized API logic
* Cleaner frontend code and architecture
* Easier error handling
* Easy refactoring if endpoints change