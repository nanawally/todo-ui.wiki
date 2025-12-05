# Authentication Microservice

## To OAuth2 or not to OAuth2, that is the question
We considered OAuth2, but chose not to use it because:
* The project already had a working JWT + Spring Security skeleton
* Adding OAuth2 would add significant workload
* For microservice/frontend authentication, JWT was sufficient

Using JWT reduced development time and kept the architecture simple.

# ToDo microservice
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

# Email Microservice