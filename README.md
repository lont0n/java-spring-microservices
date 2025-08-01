# Java Spring Microservices Architecture

A comprehensive microservices architecture built with Spring Boot, featuring authentication, patient management, billing, analytics, and API gateway services.

## 🏗️ Architecture Overview

This project implements a modern microservices architecture with the following services:

### Core Services
- **Auth Service** - JWT-based authentication and authorization
- **Patient Service** - Patient management with Kafka event streaming
- **Billing Service** - Billing operations with gRPC communication
- **Analytics Service** - Real-time analytics processing with Kafka consumer
- **API Gateway** - Spring Cloud Gateway with JWT validation and routing

### Infrastructure
- **LocalStack** - AWS services emulation for local development
- **Kafka** - Event streaming and message queuing
- **gRPC** - High-performance inter-service communication

## 📁 Project Structure

```
java-spring-microservices/
├── auth-service/           # Authentication & JWT management
├── patient-service/        # Patient management with Kafka
├── billing-service/        # Billing operations with gRPC
├── analytics-service/      # Analytics processing
├── api-gateway/           # API Gateway with routing
├── infrastructure/        # LocalStack deployment
├── integration-tests/     # End-to-end testing
├── api-requests/          # HTTP request examples
└── grpc-requests/         # gRPC request examples
```

## 🚀 Quick Start

### Prerequisites

- Java 17 or higher
- Maven 3.6+
- Docker and Docker Compose
- Git

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/lont0n/java-spring-microservices.git
   cd java-spring-microservices
   ```

2. **Start infrastructure services**
   ```bash
   # Start LocalStack and other services
   cd infrastructure
   ./localstack-deploy.sh
   ```

3. **Build all services**
   ```bash
   # Build from root directory
   mvn clean install -DskipTests
   ```

4. **Run services individually**
   ```bash
   # Auth Service
   cd auth-service && mvn spring-boot:run
   
   # Patient Service
   cd patient-service && mvn spring-boot:run
   
   # Billing Service
   cd billing-service && mvn spring-boot:run
   
   # Analytics Service
   cd analytics-service && mvn spring-boot:run
   
   # API Gateway
   cd api-gateway && mvn spring-boot:run
   ```

## 🔧 Service Configuration

### Auth Service (Port: 8081)
- JWT token generation and validation
- User authentication and authorization
- Security configuration with Spring Security

### Patient Service (Port: 8082)
- CRUD operations for patient management
- Kafka event publishing for patient events
- gRPC client for billing service communication

### Billing Service (Port: 8083)
- gRPC server for billing operations
- Account management and billing calculations
- Integration with patient service

### Analytics Service (Port: 8084)
- Kafka consumer for real-time event processing
- Analytics data aggregation and reporting
- Event-driven architecture implementation

### API Gateway (Port: 8080)
- Route management and load balancing
- JWT validation and security
- Request/response transformation

## 📡 API Documentation

### Authentication

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password"
}
```

#### Validate Token
```http
GET /api/auth/validate
Authorization: Bearer <jwt-token>
```

### Patient Management

#### Create Patient
```http
POST /api/patients
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "phoneNumber": "+1234567890",
  "dateOfBirth": "1990-01-01"
}
```

#### Get All Patients
```http
GET /api/patients
Authorization: Bearer <jwt-token>
```

#### Update Patient
```http
PUT /api/patients/{id}
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@example.com",
  "phoneNumber": "+1234567890",
  "dateOfBirth": "1990-01-01"
}
```

#### Delete Patient
```http
DELETE /api/patients/{id}
Authorization: Bearer <jwt-token>
```

### Billing (gRPC)

#### Create Billing Account
```protobuf
service BillingService {
  rpc CreateBillingAccount(CreateBillingAccountRequest) returns (CreateBillingAccountResponse);
}
```

## 🧪 Testing

### Integration Tests
```bash
cd integration-tests
mvn test
```

### Individual Service Tests
```bash
# Test auth service
cd auth-service && mvn test

# Test patient service
cd patient-service && mvn test

# Test billing service
cd billing-service && mvn test

# Test analytics service
cd analytics-service && mvn test

# Test API gateway
cd api-gateway && mvn test
```

### API Testing
Use the provided HTTP request files in the `api-requests/` directory:

- `auth-service/login.http` - Authentication requests
- `patient-service/*.http` - Patient management requests

## 🔄 Event Flow

1. **Patient Creation Flow**:
   - Client → API Gateway → Patient Service
   - Patient Service → Kafka → Analytics Service
   - Patient Service → gRPC → Billing Service

2. **Authentication Flow**:
   - Client → API Gateway → Auth Service
   - API Gateway validates JWT for subsequent requests

3. **Analytics Flow**:
   - Services → Kafka → Analytics Service
   - Real-time event processing and aggregation

## 🐳 Docker Support

Each service includes a Dockerfile for containerization:

```bash
# Build Docker images
docker build -t auth-service ./auth-service
docker build -t patient-service ./patient-service
docker build -t billing-service ./billing-service
docker build -t analytics-service ./analytics-service
docker build -t api-gateway ./api-gateway

# Run with Docker Compose
docker-compose up -d
```

## 🔐 Security

- **JWT-based authentication** for all API endpoints
- **Spring Security** configuration in auth service
- **API Gateway** JWT validation filter
- **CORS** configuration for cross-origin requests
- **Input validation** with Bean Validation

## 📊 Monitoring & Logging

- **Spring Boot Actuator** for health checks
- **Structured logging** with SLF4J
- **Metrics collection** for performance monitoring
- **Error handling** with global exception handlers

## 🚀 Deployment

### Production Considerations

1. **Environment Configuration**
   - Use `application-prod.yml` for production settings
   - Configure external databases and message queues
   - Set up proper logging and monitoring

2. **Security**
   - Use strong JWT secrets
   - Enable HTTPS/TLS
   - Configure proper CORS policies
   - Implement rate limiting

3. **Scalability**
   - Use load balancers for API Gateway
   - Configure Kafka clusters
   - Implement service discovery
   - Use container orchestration (Kubernetes)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue in this repository
- Check the documentation in each service directory
- Review the integration tests for usage examples

## 🔄 Version History

- **v1.0.0** - Initial release with core microservices
- **v1.1.0** - Added analytics service and Kafka integration
- **v1.2.0** - Enhanced security and API gateway features

---

**Built with ❤️ using Spring Boot, Kafka, gRPC, and modern microservices patterns.**
