# Java and Spring Boot Lab Experiments (1–9)

**Student Name:** Gauri Gupta  
**Course:** B.Tech Computer Science and Engineering  
**Project:** Student Management System  
**Technology:** Java, Spring Boot, Spring Data JPA, MySQL, Maven

---

## 1. Project Overview

This repository contains the implementation of Java and Spring Boot laboratory experiments (Experiments 1–9).

The project demonstrates the fundamentals of Java backend development, REST API creation, database connectivity, object-relational mapping, and CRUD operations using Spring Boot.

A Student Management System is implemented to manage student information and their associated courses.

## 2. Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- IntelliJ IDEA
- REST API
- Jakarta Validation
- Spring Security

## 3. Project Structure

```text
student-management-gauri/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/
│   │   │       ├── studentmanagementgauri/
│   │   │       │   ├── Student.java
│   │   │       │   ├── Course.java
│   │   │       │   ├── controller/
│   │   │       │   ├── repository/
│   │   │       │   └── config/
│   │   │       └── studentmanagement/exception/
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## 4. Implementation and Features

The Student Management System includes the following features:

- Add new students.
- Retrieve all students.
- Retrieve student details using ID.
- Update existing student information.
- Delete student records.
- Search students by name and email.
- Search students using partial name matching.
- Implement pagination and sorting.
- Manage courses associated with students.
- Establish one-to-many relationships using JPA.
- Apply validation to student name and email.
- Handle exceptions and HTTP responses.

## 5. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /hello | Display welcome message |
| GET | /students | Get all students |
| POST | /students | Add a new student |
| GET | /students/{id} | Get student by ID |
| PUT | /students/{id} | Update student |
| DELETE | /students/{id} | Delete student |
| GET | /students/search/name/{name} | Search by name |
| GET | /students/search/name/contains/{keyword} | Search by partial name |
| GET | /students/search/email/{email} | Search by email |
| GET | /students/page | Get paginated students |
| GET | /students/sort/name | Sort students by name |
| GET | /courses | Get all courses |
| POST | /students/{studentId}/courses | Add a course to a student |

## 6. Database Configuration

The project uses MySQL as its database and Spring Data JPA for database operations.

Configure your database credentials in `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Replace the database name and credentials according to your local MySQL configuration.

## 7. How to Run the Project

**Prerequisites:**
- Java JDK
- MySQL Server
- IntelliJ IDEA or another Java IDE
- Maven

**Steps:**

1. Clone this repository:

```bash
git clone https://github.com/gauri4104/student-management-gauri.git
```

2. Open the project in IntelliJ IDEA.

3. Configure MySQL credentials in `application.properties`.

4. Make sure MySQL Server is running.

5. Run the main Spring Boot application class:

`StudentManagementGauriApplication.java`

6. The application starts at:

`http://localhost:8081`

7. Test the REST APIs using Postman or cURL.

## 8. Sample API Request

**Add a Student**

POST `/students`

Request Body:

```json
{
  "name": "Karan Verma",
  "email": "karan@example.com"
}
```

## 9. Key Concepts and Learning Outcomes

Through these experiments, the following concepts are explored:

- Understanding Java and Spring Boot application structure.
- Creating RESTful web services.
- Understanding HTTP methods and status codes.
- Implementing CRUD operations.
- Connecting Spring Boot applications with MySQL.
- Using Spring Data JPA and Hibernate.
- Understanding entity relationships.
- Implementing validation.
- Working with pagination and sorting.
- Understanding application security and exception handling.

---

## 10. Repository

GitHub: https://github.com/gauri4104/student-management-gauri

**Author:** Gauri Gupta
