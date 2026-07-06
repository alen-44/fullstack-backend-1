User Management App Backend

A Spring Boot REST API for managing user records, using JPA/Hibernate for persistence. This repo handles the API and database logic; the React UI lives in a separate frontend repo (link below).

🔗 Frontend repo: https://github.com/alen-44/fullstack-frontend-1

Tech Stack


Java / Spring Boot
Spring Web (REST controllers)
Spring Data JPA (Hibernate)
Custom exception handling via @ControllerAdvice


Features


Full CRUD REST API for user records
Automatic SQL generation via Spring Data JPA repositories (no manual DAO code)
Graceful 404 handling for missing users via a custom exception + @ControllerAdvice
Cross Origin Resource Sharing configured to allow requests from the React frontend (http://localhost:3000)

API Endpoints

GET -> /users : Get all users<br>
GET -> /user/{id} : Get a single user by ID<br>
POST -> /user : Create a new user<br>
PUT -> /user/{id} : Update an existing user<br>
DELETE -> /user/{id} : Delete a user

User Model
id -> Long (auto-generated)<br>
name -> String<br>
username -> String<br>
email -> String<br>


Prerequisites


Java 17+
Maven
A relational database (or default in-memory config, depending on your application.properties)


Setup

bashmvn spring-boot:run

The API will run on http://localhost:8080.

CORS Configuration

Cross-origin requests are currently restricted to http://localhost:3000 in UserController.java. Update the @CrossOrigin value if your frontend runs elsewhere (e.g. a deployed URL).
