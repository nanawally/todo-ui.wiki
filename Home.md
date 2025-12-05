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

## Reasoning behind migration from MongoDB to PostgreSQL
We originally implemented the ToDo microservice using MongoDB, but later migrated to PostgreSQL because the inherent rigid structure of an SQL database gives better security when handling users. In addition, using one shared relational database type across microservices simplifies backups, debugging, and the required relation between the application's users and their associated Tasks. The option of maintaining ToDo microservice as MongoDB-based while using PostgreSQL for users would have added complexity without giving meaningful benefit.

## Shared Tags Table – Design Rationale
We need:
* tasks to have tags
* deleted tasks to have tags
* the ability to filter deleted tasks by tag
* **move tasks between tables without losing tag history**

We considered separate tag tables (tasks_tags, deleted_tags) but this was rejected due to its unnecessary complexity.

### Final Solution
* We use one Tags table.
* Each tag has a tag_type (ACTIVE, DELETED).
* When a task moves from tasks → deletedtasks, its associated tags are cloned, updated to DELETED, and assigned to the new DeletedTask entity.

## Solving ID Issues Between Task → DeletedTask
In SQL, rows cannot be moved between tables like MongoDB documents. A DeletedTask is not an updated Task — it’s a new row.

### Problem
* Tasks use an auto-generated UUID. When we “move” a task, we must preserve its ID so that its tags don’t break.
* Hibernate throws errors if you try to manually set a UUID on an entity that has @GeneratedValue.

### Solution
* Remove @GeneratedValue from DeletedTask (DeletedTasks are always created from an existing Task).
* Move UUID generation for Tasks into the service layer, not the entity.
* New Task → generate UUID automatically.
* DeletedTask → reuse existing ID.
* Restored Task → reuse DeletedTask ID.

## Preventing Hibernate From Deleting Tags Automatically
When a Task was deleted, Hibernate cascaded the delete to associated Tags. Tags need to be kept associated with the same base task, whether it is in Task or DeletedTask table.

### Solution
* Dedicated Tag entity.
* Implemented mapping logic:
* Clone tags → retarget them to new parent (Task or DeletedTask).
* Only remove original tags after safe reassignment.

## To OAuth2 or not to OAuth2, that is the question
We considered OAuth2, but chose not to use it because:
* The project already had a working JWT + Spring Security skeleton
* Adding OAuth2 would add significant workload
* For microservice/frontend authentication, JWT was sufficient

Using JWT reduced development time and kept the architecture simple.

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