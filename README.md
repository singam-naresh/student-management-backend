Student Management System – Backend API
This project is a backend-only Student Management System built using Java and Spring Boot.
It provides REST APIs to manage student records and focuses on clean backend architecture, CRUD operations, and Java backend fundamentals.
This project is designed to demonstrate entry-level, interview-ready Java backend development.
🛠 Tech Stack
Java 17
Spring Boot
Spring Data JPA (Hibernate)
MySQL
Maven
REST APIs
Postman (API testing)
🧱 Architecture
The application follows a layered architecture to ensure clean separation of concerns:
Controller – Handles HTTP requests and responses
Service – Contains business logic
Repository – Data access using Spring Data JPA
Entity – Database entity models
Exception – Centralized exception handling using @ControllerAdvice
🚀 Getting Started
Prerequisites
Java 17
Maven
MySQL
Setup Instructions
1. Clone the repository
Bash
git clone https://github.com/singam-naresh/student-management-backend.git
cd student-management-backend
2. Create MySQL Database
Create a database named student_db (or any name you prefer).
3. Configure Database
Update application.properties:
Properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=your_username
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
4. Build and Run the Application
Bash
mvn clean install
mvn spring-boot:run
5. Test APIs
Use Postman or any REST client to test the APIs.
📦 Student Entity
The Student entity contains the following fields:
id
name
email
department
year
phoneNumber
🚀 Features
Create student record
Retrieve all students
Retrieve student by ID
Update student details
Delete student record
Input validation using annotations
Proper HTTP status codes
Centralized exception handling
📮 API Endpoints
POST /students
GET /students
GET /students/{id}
PUT /students/{id}
DELETE /students/{id}
📌 Sample API Requests & Responses
Create Student
POST /students
Request:
Json
{
  "name": "Naresh",
  "email": "naresh@example.com",
  "department": "Computer Science",
  "year": 3,
  "phoneNumber": "9876543210"
}
Response:
Json
{
  "id": 1,
  "name": "Naresh",
  "email": "naresh@example.com",
  "department": "Computer Science",
  "year": 3,
  "phoneNumber": "9876543210"
}
Get Student by ID
GET /students/1
Response:
Copy code
Json
{
  "id": 1,
  "name": "Naresh",
  "email": "naresh@example.com",
  "department": "Computer Science",
  "year": 3,
  "phoneNumber": "9876543210"
}
🎯 Purpose of This Project
Practice backend CRUD operations using Java
Understand REST API development
Learn layered architecture and validation
Build interview-ready Java backend experience
🛣 Roadmap
Add pagination and sorting
Improve validation and error messages
Add unit tests using JUnit
📌 Note
This is a backend-only project.
No frontend implementation is included.
