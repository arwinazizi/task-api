# task-api

A minimal REST API built with Java and Spring Boot.

## Features

- Get all tasks
- Get task by id
- Create a new task

## Tech stack

- Java
- Spring Boot
- Maven

## Endpoints

### GET /tasks
Returns all tasks

### GET /tasks/{id}
Returns a single task by id

### POST /tasks
Creates a new task

Example request body:

```json
{
  "title": "Write job application",
  "completed": false
}


Run locally

./mvnw spring-boot:run

or

mvnw.cmd spring-boot:run

Author

Arwin Azizi