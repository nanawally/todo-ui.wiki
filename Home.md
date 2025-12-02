# Welcome to the wiki for our ToDo application!

## Repos:



## Reasoning behind migration from MongoDB to PostgreSQL
SQL is better for handing users, while MongoDB is better suited to how we want to build our database. We felt it was more efficient to redo query syntax and other code for db migration of the ToDo ms, rather than attempt to use separate databases for users and todo lists.

## Reasoning behind a shared tags table
If deletedtasks had been created straight in their table, it may have been more useful to have separate tables for tasks_tags and deletedtasks_tags. As it is - we need to be able to filter the deletedtasks table by it's tags, and be able to smoothly move tasks between the tasks and deletedtasks tables - we instead decided to have a shared tags table and utilize @SQLRestriction **(no longer accurate)** and tags_type to differ between tags connected to, essentially, tasks_id or deletedtasks_id.

## Solving ID issues
Rows cannot be "moved" from one table to another in SQL, as documents can be moved in MongoDB. Since each Task has an auto-generated UUID, and we "move" rows by mapping the Task-to-be-moved onto a new DeletedTask (and vice versa) where we keep the ID intact (so its associated tags can still be found), Hibernate throws errors when it attempts to reconcile creating an auto-generated ID with an ID being manually set in an object instance. To get around this, we remove all ID generation for DeletedTasks (as they are never created "as they are" anyway, all tasks start as Tasks), and move the generation of UUID for Tasks out of Entity and into the service layer. This way, we can choose to generate an ID only when a completely new Task is created, and not generate one when a "new" Task is created _from_ a DeletedTask.

## Solving deleted tags issue
When a task is moved from task table to deletedtask table, Hibernate automatically detects which tags are connected to the parent element and deletes them as well. In order to get around this, we create a new Entity called Tag. This allows us to use List<Tag>: much like how the Task's information gets mapped onto a new DeletedTask before the original Task is deleted, the List<Tag> associated with the Task is mapped onto a new List, has its TaskType changed from ACTIVE to DELETED, is connected to the new DeletedTask, and the original List<Tag> then deleted.

## To OAuth2 or not to OAuth2, that is the question
We wanted to use the bones of the Spring Security application we had already built in class to further build upon and make it a microservice. Since we managed to get it working by authenticating requests from the frontend and creating jwt tokens to send in return, we did not feel a need to use a third-party library for authentication.

## Frontend architecture
We decided to not use any route.ts since we have a reasonably robust JWT and CORS implementation. Instead we will use services (_service -> taskservice.ts etc) where each .ts service file directly corresponds to a backend Controller. This way, we can collect multiple controller endpoints in one frontend endpoint (i.e., controller endpoints "/all", "/new", "/search/{id}" etc can all be called in the same page.tsx).