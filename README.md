# Student Management System

A backend application built using **Java and Spring Boot** to manage student-related information. The project uses Spring Data JPA for database operations and MySQL for data persistence.

## 🚀 Tech Stack

- **Java 21**
- **Spring Boot**
- **Spring Data JPA**
- **MySQL**
- **Spring Security**
- **Maven**
- **Bean Validation**

## ✨ Key Features

The application is designed around backend student management. Its implemented features depend on the controllers, services, entities, and repositories included in the project.

Core areas include:
- Student data management
- Database integration using Spring Data JPA
- Input validation
- Spring Security integration

## 🏗️ Architecture

The application follows the Spring Boot backend approach, with components organized according to their responsibilities.

- **Controller Layer:** Handles incoming HTTP requests, if REST controllers are implemented.
- **Service Layer:** Contains business logic, if a service layer is implemented.
- **Repository Layer:** Handles database operations using Spring Data JPA.
- **Entity Layer:** Represents application data mapped to database tables.
- **Database:** MySQL stores persistent application data.

## ⚙️ Prerequisites

Before running the project, ensure you have:

- Java Development Kit (JDK) 21
- MySQL Server
- Maven, or use the included Maven Wrapper
- An IDE such as IntelliJ IDEA or Eclipse

## 📥 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Naman01B/student-management.git
cd student-management
```

### 2. Configure MySQL

Create a MySQL database for the application.

```sql
CREATE DATABASE student_management;
```

Configure your database connection in `src/main/resources/application.properties` or `application.yml`, according to your project configuration.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_management
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
```

Replace the username and password with your local MySQL credentials. Use the JPA schema setting appropriate for your environment.

### 3. Run the application

On Windows:

```bash
mvnw.cmd spring-boot:run
```

On Linux or macOS:

```bash
./mvnw spring-boot:run
```

Alternatively, open the project in IntelliJ IDEA and run the main Spring Boot application class.

## 🧪 Testing

Run the automated tests using the Maven Wrapper.

Windows:

```bash
mvnw.cmd test
```

Linux or macOS:

```bash
./mvnw test
```

## 📚 Learning Objectives

- Understanding Spring Boot application development
- Working with Spring Data JPA and relational databases
- Configuring MySQL database connectivity
- Applying validation and security dependencies
- Managing Java project dependencies with Maven

## 👨‍💻 Author

**Naman Kannojiya**

GitHub: [Naman01B](https://github.com/Naman01B)

## 📄 License

No license has been specified in this README. Add a license file if you intend to define how others may use, modify, or distribute the project.
