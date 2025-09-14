# Car Dealership Management System

A comprehensive microservices-based car dealership management system built with .NET 9, featuring role-based access control, OTP authentication, and a complete financial ledger system.

## 🏗️ Architecture Overview

The system consists of 3 fully containerized microservices demonstrating polyglot persistence and distributed system design:

1. **UserManagementService** (Port 5001) - PostgreSQL/EF Core (`usermanagement` database)
2. **VehicleService** (Port 5002) - MongoDB (`VehicleDb` database)
3. **CoreTransactionsService** (Port 5003) - PostgreSQL/EF Core (`CoreTransactionsDB` database)

### Key Features

- 🔐 **OTP-Protected Operations** (Login, Register, Purchase, Vehicle Updates)
- 👥 **Role-Based Access Control** (Admin/Customer)
- 💰 **Double-Entry Bookkeeping** with immutable ledger
- 🚗 **Flexible Vehicle Management** with MongoDB
- 🔄 **Transaction State Management** (Pending→Confirmed→Settled→Failed)
- 🔁 **Automatic Retry Mechanism** for failed transactions
- 🏗️ **Microservices Architecture** with inter-service communication
- 📊 **Complete Financial Audit Trail**
- 🐳 **Full Docker Containerization** with Docker Compose orchestration
- 🗄️ **Database Isolation** - Each service has its own dedicated database

## 🚀 Quick Start

### Prerequisites

- **Docker and Docker Compose** (required for containerized deployment)
- .NET 9 SDK (only for local development)
- PostgreSQL and MongoDB (automatically handled by Docker Compose)

### Using Docker (Recommended)

1. **Clone and navigate to the project:**
   ```bash
   cd /path/to/car-dealer-assessment
   ```

2. **Start all services and databases:**
   ```bash
   docker-compose up --build -d
   ```

3. **Verify all containers are running:**
   ```bash
   docker-compose ps
   ```
   You should see 5 containers running:
   - `car-dealer-user-service` (Port 5001)
   - `car-dealer-vehicle-service` (Port 5002) 
   - `car-dealer-transaction-service` (Port 5003)
   - `car-dealer-postgres` (Port 5433)
   - `car-dealer-mongodb` (Port 27018)

4. **Access the services:**
   - UserManagement API: http://localhost:5001/swagger
   - Vehicle API: http://localhost:5002/swagger
   - CoreTransactions API: http://localhost:5003/swagger

5. **🚀 Quick Database Seeding (Optional but Recommended):**
   ```bash
   # Run comprehensive seeding script for immediate testing
   ./seed-database.sh
   ```
   This script provides:
   - ✅ Pre-configured user accounts with funded wallets ($100K+ balances)
   - ✅ Valid JWT tokens (1-hour duration, bypasses OTP)
   - ✅ Linked data across all 3 databases
   - ✅ Ready-to-use curl commands for testing
   - ✅ Vehicle IDs and test scenarios
   
   See [SEED_SCRIPT_README.md](SEED_SCRIPT_README.md) for detailed usage.

### Local Development (Optional)

For local development without Docker:

1. **Start databases:**
   ```bash
   # PostgreSQL (for UserManagement and CoreTransactions)
   docker run -d -p 5433:5432 --name postgres \
     -e POSTGRES_USER=cardealer \
     -e POSTGRES_PASSWORD=cardealer123 \
     -e POSTGRES_DB=postgres \
     postgres:16

   # MongoDB (for VehicleService)
   docker run -d -p 27018:27017 --name mongodb \
     -e MONGO_INITDB_ROOT_USERNAME=admin \
     -e MONGO_INITDB_ROOT_PASSWORD=admin123 \
     mongo:7.0
   ```

2. **Create databases:**
   ```bash
   # Create UserManagement database
   docker exec postgres psql -U cardealer -d postgres -c "CREATE DATABASE usermanagement;"
   
   # Create CoreTransactions database
   docker exec postgres psql -U cardealer -d postgres -c "CREATE DATABASE \"CoreTransactionsDB\";"
   ```

3. **Run EF migrations:**
   ```bash
   cd UserManagementService
   ConnectionStrings__DefaultConnection="Host=localhost;Port=5433;Database=usermanagement;Username=cardealer;Password=cardealer123" dotnet ef database update
   
   cd ../CoreTransactionsService
   ConnectionStrings__DefaultConnection="Host=localhost;Port=5433;Database=CoreTransactionsDB;Username=cardealer;Password=cardealer123" dotnet ef database update
   ```

4. **Run each service:**
   ```bash
   # Terminal 1 - UserManagement Service
   cd UserManagementService
   dotnet run --urls="http://localhost:5001"

   # Terminal 2 - Vehicle Service  
   cd VehicleService
   dotnet run --urls="http://localhost:5002"

   # Terminal 3 - CoreTransactions Service
   cd CoreTransactionsService
   dotnet run --urls="http://localhost:5003"
   ```

## 📋 Sample Data

The system automatically seeds with sample data on startup:

### Users
- **Admin**: `admin` / `Admin123!`
- **Customer**: `johndoe` / `Customer123!`

### Customer Accounts
- User 2: $100,000 balance
- User 3: $75,000 balance  
- User 4: $50,000 balance

### Vehicles
- 10+ sample vehicles from various makes (Toyota, Honda, Ford, BMW, Tesla, etc.)
- Prices ranging from $25,500 to $58,000

## 🔧 API Usage Examples

### 1. User Registration with OTP

```bash
# Register new customer
curl -X POST http://localhost:5001/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "newcustomer",
    "email": "customer@example.com", 
    "password": "Password123!",
    "role": 1
  }'

# Check console output for OTP code, then verify
curl -X POST http://localhost:5001/api/v1/auth/verify-registration-otp \
  -H "Content-Type: application/json" \
  -d '{
    "otpToken": "[TOKEN_FROM_PREVIOUS_RESPONSE]",
    "otpCode": "[6_DIGIT_CODE_FROM_CONSOLE]"
  }'
```

### 2. User Login with OTP

```bash
# Initiate login
curl -X POST http://localhost:5001/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe",
    "password": "Customer123!"
  }'

# Check console for OTP, then verify to get JWT
curl -X POST http://localhost:5001/api/v1/auth/verify-login-otp \
  -H "Content-Type: application/json" \
  -d '{
    "otpToken": "[TOKEN_FROM_LOGIN]",
    "otpCode": "[6_DIGIT_CODE_FROM_CONSOLE]"
  }'
```

### 3. Browse Vehicles

```bash
# Get all vehicles with filtering
curl -X GET "http://localhost:5002/api/v1/vehicles?make=Toyota&minPrice=20000&maxPrice=50000&page=1&pageSize=5"

# Search vehicles
curl -X GET "http://localhost:5002/api/v1/vehicles/search?query=sedan&page=1&pageSize=10"

# Get specific vehicle
curl -X GET http://localhost:5002/api/v1/vehicles/[VEHICLE_ID]
```

### 4. Vehicle Purchase Flow (Customer)

```bash
# Initiate purchase (requires JWT token from login)
curl -X POST http://localhost:5003/api/v1/transactions/purchase-request \
  -H "Authorization: Bearer [JWT_TOKEN]" \
  -H "Content-Type: application/json" \
  -d '{
    "vehicleId": "[VEHICLE_ID]",
    "amount": 28500,
    "vehicleVIN": "1HGCM82633A123456",
    "vehicleDescription": "2023 Toyota Camry"
  }'

# Check console for OTP, then complete purchase
curl -X POST http://localhost:5003/api/v1/transactions/verify-purchase-otp \
  -H "Authorization: Bearer [JWT_TOKEN]" \
  -H "Content-Type: application/json" \
  -d '{
    "otpToken": "[PURCHASE_OTP_TOKEN]",
    "otpCode": "[6_DIGIT_CODE_FROM_CONSOLE]"
  }'
```

### 5. Admin Operations

```bash
# Add new vehicle (Admin only, requires OTP)
curl -X POST http://localhost:5002/api/v1/vehicles \
  -H "Authorization: Bearer [ADMIN_JWT_TOKEN]" \
  -H "Content-Type: application/json" \
  -d '{
    "make": "Lexus",
    "model": "ES 350", 
    "year": 2023,
    "price": 45000,
    "vin": "JTHBK1GG8N2123456",
    "color": "Black",
    "mileage": 5000,
    "fuelType": "Gasoline",
    "transmission": "Automatic",
    "cylinders": 6
  }'

# Process sale (settle transaction)
curl -X POST http://localhost:5003/api/v1/transactions/process-sale \
  -H "Authorization: Bearer [ADMIN_JWT_TOKEN]" \
  -H "Content-Type: application/json" \
  -d '{
    "transactionId": 1,
    "notes": "Sale completed successfully"
  }'

# View all customer accounts
curl -X GET http://localhost:5003/api/v1/accounts \
  -H "Authorization: Bearer [ADMIN_JWT_TOKEN]"
```

### 6. Transaction History

```bash
# Get customer transaction history
curl -X GET http://localhost:5003/api/v1/transactions/history \
  -H "Authorization: Bearer [CUSTOMER_JWT_TOKEN]"

# Get specific transaction
curl -X GET http://localhost:5003/api/v1/transactions/[TRANSACTION_ID] \
  -H "Authorization: Bearer [JWT_TOKEN]"
```

## 🔒 Security Features

### OTP Authentication
- **Protected Operations**: Login, Register, Purchase Request, Update Vehicle
- **6-digit codes** with 5-minute expiration
- **Console simulation** for easy testing (easily swappable for SMS/email)
- **Single-use codes** with attempt limiting

### JWT Authentication
- **Shared secret** across all services
- **Role-based claims** (Admin/Customer)
- **24-hour expiration** (configurable)
- **Stateless validation** in each service

### Input Validation
- **Model validation** with data annotations
- **SQL injection prevention** with EF Core
- **NoSQL injection prevention** with MongoDB driver
- **Password hashing** with BCrypt

## 💰 Financial System

### Double-Entry Bookkeeping
Every transaction creates offsetting ledger entries:
- **Customer Account** (Debit: -$28,500)
- **Dealer Revenue** (Credit: +$28,500)

### Transaction States
1. **Pending** - Initial state, awaiting OTP verification
2. **Confirmed** - Payment processed, ledger entries created  
3. **Settled** - Vehicle transferred, sale complete
4. **Failed** - Transaction failed, eligible for retry

### Account Types
- **CustomerBalance** - Customer wallet balances
- **DealerRevenue** - Dealer earnings tracking
- **InventoryAsset** - Vehicle inventory valuation (future use)

## 🔄 Retry Mechanism

Failed transactions are automatically retried:
- **Maximum 3 retry attempts**
- **5-minute delay** between retries
- **Exponential backoff** (future enhancement)
- **Admin override** capability

## 🏗️ Technical Architecture

### Microservices Design
- **Service isolation** with independent databases
- **HTTP-based communication** between services
- **Shared JWT authentication** across services
- **Docker containerization** for easy deployment

### Polyglot Persistence
- **PostgreSQL/EF Core**: Relational data with separate databases per service
  - `usermanagement` - User accounts, OTPs, authentication
  - `CoreTransactionsDB` - Accounts, transactions, ledger entries
- **MongoDB**: Document data for flexible vehicle schemas (`VehicleDb`)
- **Complete Database Isolation**: Each microservice has its own database

### Data Patterns
- **Repository Pattern** for data access abstraction
- **Service Layer** for business logic
- **DTO Pattern** for API contracts
- **Entity Framework** with proper relationships

## 🐛 Error Handling

- **Global exception handling** with consistent error responses
- **Structured logging** with correlation IDs
- **Input validation** with detailed error messages
- **Circuit breaker** pattern for external service calls (future)

## 📊 Monitoring & Observability

- **Structured logging** with Serilog (future enhancement)
- **Health checks** for service monitoring
- **Metrics collection** with OpenTelemetry (future)
- **Distributed tracing** (future enhancement)

## 🧪 Testing

### Manual Testing
1. **Use Swagger UI** for interactive API testing
2. **Check console output** for OTP codes
3. **Monitor logs** for transaction processing
4. **Verify database state** changes

### Automated Testing (Future)
- Unit tests for business logic
- Integration tests for API endpoints
- End-to-end tests for complete workflows
- Load testing for performance validation

## 🔧 Configuration

### Database Credentials

**PostgreSQL** (Port 5433):
- **usermanagement** database (UserManagementService)
  - Host: localhost, Port: 5433
  - Database: usermanagement
  - Username: cardealer, Password: cardealer123

- **CoreTransactionsDB** database (CoreTransactionsService) 
  - Host: localhost, Port: 5433
  - Database: CoreTransactionsDB
  - Username: cardealer, Password: cardealer123

**MongoDB** (Port 27018):
- Host: localhost, Port: 27018
- Database: VehicleDb
- Username: admin, Password: admin123

### Service Ports
- UserManagementService: 5001
- VehicleService: 5002  
- CoreTransactionsService: 5003
- PostgreSQL: 5433
- MongoDB: 27018

### Sample User Accounts
- **Admin**: username: `admin`, password: `Admin123!`
- **Customer**: username: `johndoe`, password: `Customer123!`

## 🐳 Docker Configuration

The system includes complete Docker containerization:

### Docker Compose Services
```yaml
services:
  postgres:           # PostgreSQL 16 with persistent volumes
  mongodb:            # MongoDB 7.0 with authentication  
  user-service:       # UserManagementService
  vehicle-service:    # VehicleService
  transaction-service: # CoreTransactionsService
```

### Container Management
```bash
# Start all services
docker-compose up --build -d

# View logs
docker-compose logs -f [service-name]

# Stop all services  
docker-compose down

# Remove volumes (reset databases)
docker-compose down -v
```

### Health Checks
All services include health checks for dependency management and service readiness monitoring.

## 📝 API Documentation

Each service provides OpenAPI/Swagger documentation:
- http://localhost:5001/swagger (UserManagement)
- http://localhost:5002/swagger (Vehicle)
- http://localhost:5003/swagger (CoreTransactions)

## 🚧 Future Enhancements

### Planned Features
- [ ] Real SMS/Email OTP delivery
- [ ] Event-driven architecture with message queues
- [ ] API Gateway with rate limiting
- [ ] Microservice discovery with Consul
- [ ] Distributed caching with Redis
- [ ] Background job processing with Hangfire
- [ ] Real-time notifications with SignalR
- [ ] Comprehensive test suite
- [ ] Performance monitoring and alerts
- [ ] Database migrations and versioning

### Production Readiness
- [ ] Kubernetes deployment manifests
- [ ] CI/CD pipeline configuration
- [ ] Environment-specific configurations
- [ ] Security hardening
- [ ] Performance optimization
- [ ] Disaster recovery procedures

## 🤝 Development Guidelines

### Code Standards
- Follow SOLID principles
- Use explicit type declarations (no `var`)
- Implement proper error handling
- Write meaningful commit messages
- Follow repository naming conventions

### Architecture Principles
- Publish from service layer, not controllers
- Maintain service boundaries
- Ensure data consistency
- Implement proper logging
- Follow security best practices

## 📞 Support & Contact

For questions or issues with this assessment:
1. Check the API documentation in Swagger UI
2. Review the console output for OTP codes
3. Examine the Docker Compose logs
4. Verify service connectivity and configurations

---

**Built with ❤️ using .NET 9, MongoDB, Docker, and modern microservices patterns**