To-Do REST API using Spring Boot
Project Description

This is a simple To-Do REST API developed using Java and Spring Boot.

It allows users to create, view, update, delete and filter tasks using REST API endpoints.

Technologies Used
Java 17+
Spring Boot
Spring Web
Spring Data JPA
H2 Database
Validation
Maven
JUnit
MockMvc
Features
Add a new task.
View all tasks.
Search task by ID.
Update task.
Delete task.
Filter tasks by status.
Validate input using @NotBlank.
Return 400 for invalid input.
Return 404 for missing tasks.
Task Fields
Field	Description
id	Unique task ID
title	Task title
description	Task description
status	PENDING or DONE
dueDate	Task due date
API Endpoints
Method	Endpoint	Description
GET	/api/tasks	Get all tasks
GET	/api/tasks/{id}	Get task by ID
POST	/api/tasks	Create task
PUT	/api/tasks/{id}	Update task
DELETE	/api/tasks/{id}	Delete task
GET	/api/tasks?status=DONE	Filter tasks
Example POST Request
json
{
  "title": "Learn Java",
  "description": "Learn Spring Boot",
  "status": "PENDING",
  "dueDate": "2027-01-10"
}

How to Run
Requirements
Java JDK 17 or later
VS Code or another Java editor
Steps
Clone the GitHub repository.
Open the project folder.
Open the terminal.
Run:
bash
./mvnw spring-boot:run


On Windows:

bash
mvnw.cmd spring-boot:run

Open Postman.
Test the API at http://localhost:8080/api/tasks.
Run Tests
bash
./mvnw test

Database

This project uses an H2 in-memory database.

H2 Console: http://localhost:8080/h2-console

Database URL: jdbc:h2:mem:tododb

Username: sa

Password: empty

Project Structure
text
todoapi/
├── src/main/java/com/example/todoapi/
│   ├── TodoapiApplication.java
│   ├── Task.java
│   ├── TaskRepository.java
│   ├── TaskController.java
│   ├── TaskNotFoundException.java
│   └── GlobalExceptionHandler.java
├── src/main/resources/
│   └── application.properties
├── src/test/java/com/example/todoapi/
│   └── TaskApiTest.java
├── pom.xml
├── mvnw
└── mvnw.cmd

Conclusion

This project helped me understand Spring Boot, REST API development, database connectivity, CRUD operations, validation, exception handling and API testing.
