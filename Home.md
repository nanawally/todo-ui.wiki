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
* move tasks between tables without losing tag history

We considered separate tag tables (tasks_tags, deleted_tags) but this was rejected due to its unnecessary complexity.

### Final Solution
* We use one Tags table.
* Each tag has a tag_type (ACTIVE, DELETED).
* When a task moves from tasks → deletedtasks, its associated tags are cloned, updated to DELETED, and assigned to the new DeletedTask entity.

## Solving ID issues
Rows cannot be "moved" from one table to another in SQL, as documents can be moved in MongoDB. Since each Task has an auto-generated UUID, and we "move" rows by mapping the Task-to-be-moved onto a new DeletedTask (and vice versa) where we keep the ID intact (so its associated tags can still be found), Hibernate throws errors when it attempts to reconcile creating an auto-generated ID with an ID being manually set in an object instance. To get around this, we remove all ID generation for DeletedTasks (as they are never created "as they are" anyway, all tasks start as Tasks), and move the generation of UUID for Tasks out of Entity and into the service layer. This way, we can choose to generate an ID only when a completely new Task is created, and not generate one when a "new" Task is created _from_ a DeletedTask.

## Solving deleted tags issue
When a task is moved from task table to deletedtask table, Hibernate automatically detects which tags are connected to the parent element and deletes them as well. In order to get around this, we create a new Entity called Tag. This allows us to use List<Tag>: much like how the Task's information gets mapped onto a new DeletedTask before the original Task is deleted, the List<Tag> associated with the Task is mapped onto a new List, has its TaskType changed from ACTIVE to DELETED, is connected to the new DeletedTask, and the original List<Tag> then deleted.

## To OAuth2 or not to OAuth2, that is the question
We wanted to use the bones of the Spring Security application we had already built in class to further build upon and make it a microservice. Since we managed to get it working by authenticating requests from the frontend and creating jwt tokens to send in return, we did not feel a need to use a third-party library for authentication.

## Frontend architecture
We decided to not use any route.ts since we have a reasonably robust JWT and CORS implementation. Instead we will use services (_service -> taskservice.ts etc) where each .ts service file directly corresponds to a backend Controller. This way, we can collect multiple controller endpoints in one frontend endpoint (i.e., controller endpoints "/all", "/new", "/search/{id}" etc can all be called in the same page.tsx).