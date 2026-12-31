 # Full-Stack Polling & Voting Application
  
    A full-stack polling and voting web application built with **Java**, **Spring Boot**, **Spring Security (JWT)**, **Spring Data JPA**, **MySQL**, **React**, and 
    **Ant Design**. Users can register, authenticate securely, create multi-choice polls with custom expiration times, vote, and view live poll analytics and user  
    profiles.
  
    ## Features
  
    - **Stateless JWT Authentication:** User signup and login powered by Spring Security and JSON Web Tokens.
    - **Role-Based Access Control:** Supports `ROLE_USER` and `ROLE_ADMIN` permissions.
    - **Poll Management:** Create polls with multiple choices and configurable expiration duration (days/hours).
    - **Real-Time Voting & Results:** Vote on active polls and view aggregated vote counts and percentage breakdowns. 
    - **User Profiles:** View user summary, created polls, and participated polls with pagination.
    - **Auditing:** Automatic `createdAt`, `updatedAt`, `createdBy`, and `updatedBy` tracking via Spring Data JPA auditing. 
  
    ## Tech Stack 
  
    - **Backend:** Java, Spring Boot, Spring Security, JWT, Spring Data JPA (Hibernate), MySQL, Maven
    - **Frontend:** React, Ant Design, React Router, CSS3 
    - **DevOps:** Docker, Docker Compose, Kubernetes manifests (`deployments/`)
  
    ## Project Structure 
  
    ```text
    spring-boot-react-polling-app/
    ├── polling-app-server/      # Spring Boot REST API + Spring Security + JPA
    ├── polling-app-client/      # React + Ant Design frontend 
    ├── deployments/             # Kubernetes deployment manifests
    └── docker-compose.yml       # Multi-container setup (MySQL + Server + Client)
  
  Key API Endpoints 
  
   Method                                               │ Endpoint                                            │ Description
  ──────────────────────────────────────────────────────┼─────────────────────────────────────────────────────┼─────────────────────────────────────────────────────
   POST                                                 │ /api/auth/signup                                    │ Register a new user
   POST                                                 │ /api/auth/signin                                    │ Authenticate user and return JWT
   GET                                                  │ /api/polls                                          │ Get paginated list of polls
   POST                                                 │ /api/polls                                          │ Create a new poll (authenticated)
   GET                                                  │ /api/polls/{pollId}                                 │ Get poll details by ID
   POST                                                 │ /api/polls/{pollId}/votes                           │ Cast a vote on a poll
   GET                                                  │ /api/users/{username}                               │ Get user profile details
                                                                                                                                                                    
  Local Setup                                                                                                                                                       
                                                                                                                                                                    
  Prerequisites                                                                                                                                                     
                                                                                                                                                                    
  • Java 11+ & Maven                                                                                                                                                
  • Node.js & npm/yarn                                                                                                                                              
  • MySQL 8+ (or Docker)                                                                                                                                            
                                                                                                                                                                    
  1. Backend (polling-app-server)                                                                                                                                   
                                                                                                                                                                    
  1. Clone the repository:                                                                                                                                          
    git clone https://github.com/ayushkumaryadav2204-eng/spring-boot-react-polling-app.git                                                                          
    cd spring-boot-react-polling-app/polling-app-server                                                                                                             
                                                                                                                                                                    
  2. Create the MySQL database:                                                                                                                                     
    CREATE DATABASE polling_app;                                                                                                                                    
                                                                                                                                                                    
  3. Update src/main/resources/application.properties with your MySQL username and password.                                                                        
  4. Run the Spring Boot application:                                                                                                                               
    ./mvnw spring-boot:run
  The backend will start at http://localhost:8080.
  
  2. Frontend (polling-app-client)
  
  1. Open a new terminal and navigate to the client directory:
    cd polling-app-client
    npm install
    npm start
  The frontend will start at http://localhost:3000.
  
  3. Run with Docker Compose
  
    docker-compose up --build
  
  • Backend: http://localhost:8080
  • Frontend: http://localhost:9090
