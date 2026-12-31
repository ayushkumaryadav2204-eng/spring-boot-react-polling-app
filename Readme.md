# Full-Stack Polling & Voting Web Application

A full-stack polling and voting application built with **Java 11**, **Spring Boot**, **Spring Security (JWT)**, **Spring Data JPA**, **MySQL**, **React.js**, and **Ant Design**.

![App Screenshot](screenshot.png)

## Tech Stack

- **Backend:** Java 11, Spring Boot, Spring Security, JWT, Spring Data JPA, Hibernate, RESTful APIs, Maven
- **Frontend:** React.js, Ant Design, HTML5, CSS3, JavaScript (ES6+)
- **Database:** MySQL
- **DevOps / Containerization:** Docker, Docker Compose

## Features

- User registration and login with stateless **JWT** authentication
- Role-based authorization (`ROLE_USER`, `ROLE_ADMIN`)
- Create polls with multiple choices and expiration duration
- Vote on active polls and view real-time vote counts and percentages
- User profile pages showing created polls and voted polls

## Setup Instructions

### 1. Backend (`polling-app-server`)

1. Clone the repository:
   ```bash
   git clone https://github.com/ayushkumaryadav2204-eng/spring-boot-react-polling-app.git
   cd spring-boot-react-polling-app/polling-app-server
   ```

2. Create a MySQL database:
   ```sql
   CREATE DATABASE polling_app;
   ```

3. Update `src/main/resources/application.properties` with your MySQL `spring.datasource.username` and `spring.datasource.password`.

4. Run the Spring Boot server:
   ```bash
   mvn spring-boot:run
   ```
   The backend starts on `http://localhost:8080`.

   Or build and run the JAR:
   ```bash
   mvn package
   java -jar target/polls-0.0.1-SNAPSHOT.jar
   ```

5. **Default Roles:** `src/main/resources/data.sql` seeds `ROLE_USER` and `ROLE_ADMIN` on startup. New users are assigned `ROLE_USER` by default.

### 2. Frontend (`polling-app-client`)

1. Navigate to the client directory:
   ```bash
   cd ../polling-app-client
   ```

2. Install dependencies and start the React app:
   ```bash
   npm install && npm start
   ```
   The frontend starts on `http://localhost:3000`.
