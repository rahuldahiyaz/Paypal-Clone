# PayPal Clone - Reward Service System

## Project Overview

A comprehensive microservice-based payment platform inspired by PayPal, featuring an integrated reward points system. This project demonstrates a scalable, event-driven architecture using modern Java technologies and cloud-native patterns.

## Key Features

- **Microservice Architecture**: Five independently deployable services communicating via REST APIs and Kafka messaging
- **Reward Points System**: Automatic calculation and distribution of reward points based on transaction amounts
- **User Management**: Secure authentication and authorization with JWT tokens
- **Transaction Processing**: Financial transaction handling with validation and status tracking
- **Real-time Notifications**: Event-driven notifications for transactions and rewards
- **API Gateway**: Centralized routing and authentication for all microservices

## Technology Stack

- **Backend**: Java 17, Spring Boot 3.5.0, Spring Security, Spring Data JPA
- **Messaging**: Apache Kafka for event-driven communication
- **Database**: MySQL (configured in individual service application.yml files)
- **Build Tool**: Maven (Multi-module project structure)
- **Containerization**: Docker-ready services with provided docker-compose configuration
- **API Documentation**: RESTful APIs with proper validation

## Services Architecture

### 1. Reward Service (Core Feature)
Manages the reward points system:
- Consumes transaction events from Kafka
- Calculates reward points (100 points per dollar spent)
- Prevents duplicate reward distribution
- Persists reward data to dedicated database

### 2. Transaction Service
Handles financial transactions:
- Processes money transfers between users
- Validates transaction amounts and user balances
- Publishes transaction events to Kafka for downstream services
- Maintains transaction history and status tracking

### 3. User Service
Manages user accounts and security:
- User registration and authentication
- JWT-based security implementation
- Password encryption and storage
- Role-based access control

### 4. Notification Service
Provides real-time user notifications:
- Consumes events from Kafka topics
- Processes and stores notification data
- Enables notification retrieval for frontend applications

### 5. API Gateway
Acts as the entry point for all client requests:
- Routes requests to appropriate microservices
- Implements JWT authentication filtering
- Provides centralized security enforcement

## System Design Highlights

- **Event-Driven Architecture**: Asynchronous communication between services using Apache Kafka ensures loose coupling and improved scalability
- **Data Consistency**: Each service maintains its own database following microservice best practices
- **Security**: JWT-based authentication and authorization across all services
- **Scalability**: Containerized services can be independently scaled based on demand
- **Fault Tolerance**: Resilient design with proper error handling and retry mechanisms

## How It Works

1. Users authenticate through the User Service via the API Gateway
2. Authenticated users initiate transactions through the Transaction Service
3. Upon successful transaction processing:
   - Transaction Service publishes an event to Kafka
   - Reward Service consumes the event and calculates reward points (amount × 100)
   - Notification Service sends real-time updates to users
4. All interactions are routed through the API Gateway for centralized security

## Setup and Installation

### Prerequisites
- Java 17 or higher
- Maven 3.6+
- Docker and Docker Compose (for Kafka)
- IDE with Spring Boot support (IntelliJ IDEA, Eclipse, VS Code)

### Running the Application

1. **Start Kafka using Docker Compose:**
   ```bash
   docker-compose up -d
   ```
   This will start Zookeeper on port 2181 and Kafka on port 9092.

2. **Build the project:**
   ```bash
   mvn clean install
   ```

3. **Run each service individually:**
   ```bash
   # Run User Service (port 8081)
   cd user-service
   mvn spring-boot:run
   
   # Run Transaction Service (port 8082)
   cd transaction-service
   mvn spring-boot:run
   
   # Run Notification Service (port 8084)
   cd notification-service
   mvn spring-boot:run
   
   # Run Reward Service (port 8089)
   cd reward-service
   mvn spring-boot:run
   
   # Run API Gateway (port 8080)
   cd api-gateway
   mvn spring-boot:run
   ```

### Service Endpoints

- **API Gateway**: http://localhost:8080
- **User Service**: http://localhost:8081
- **Transaction Service**: http://localhost:8082
- **Notification Service**: http://localhost:8084
- **Reward Service**: http://localhost:8089

### API Usage Examples

1. **User Registration:**
   ```bash
   curl -X POST http://localhost:8080/auth/signup \
     -H "Content-Type: application/json" \
     -d '{"name":"John Doe","email":"john@example.com","password":"password123"}'
   ```

2. **User Login:**
   ```bash
   curl -X POST http://localhost:8080/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"john@example.com","password":"password123"}'
   ```

3. **Create Transaction:**
   ```bash
   curl -X POST http://localhost:8080/api/transactions/transfer \
     -H "Authorization: Bearer YOUR_JWT_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"senderId":1,"receiverId":2,"amount":50.0}'
   ```



#### Key Components Explained

1. **Kafka Integration**: Each service uses Spring Kafka for messaging:
   - Transaction Service produces events to Kafka topics
   - Reward and Notification Services consume events from Kafka topics
   - Configuration is in each service's `application.yml` file

2. **Entity Models**: Each service has its own entity models:
   - [User.java](user-service/src/main/java/com/paypal/user_service/entity/User.java) - User entity with authentication details
   - [Transaction.java](transaction-service/src/main/java/com/paypal/transaction_service/entity/Transaction.java) - Transaction entity with sender, receiver, and amount
   - [Reward.java](reward-service/src/main/java/com/paypal/reward_service/entity/Reward.java) - Reward entity with points calculation

3. **Security Implementation**: JWT-based authentication:
   - User Service generates JWT tokens upon login
   - API Gateway validates JWT tokens for protected endpoints
   - Security configurations in respective service config files

4. **Database Configuration**: Each service uses H2 in-memory database for development:
   - Configured in `application.yml` files
   - JPA repositories for data access
   - Automatic schema generation with `ddl-auto: update`

