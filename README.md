# Car Dealer Management System

A .NET 9 microservices-based car dealership API with role-based access control and OTP authentication.

## Overview

This system implements a complete car dealership management platform with user authentication, vehicle inventory management, and financial transaction processing.

**Key Features:**
- User registration/login with OTP verification
- Role-based access control (Admin/Customer)
- Vehicle inventory management
- Purchase transactions with wallet system
- RESTful APIs with Swagger documentation

## Architecture

The system consists of 3 microservices with isolated databases:

![Architecture Diagram](architecture-diagram.png)

**Service Responsibilities:**
- **UserManagement**: Authentication, OTP, user accounts
- **VehicleService**: Vehicle CRUD operations, inventory
- **CoreTransactions**: Wallets, purchases, financial ledger

## Prerequisites

- Docker and Docker Compose
- .NET 9 SDK (for local development only)

## Quick Start

### 1. Start Services

```bash
docker-compose up --build -d
```

### 2. Verify Running

```bash
docker-compose ps
```

Expected containers:
- `car-dealer-user-service` (Port 5001)
- `car-dealer-vehicle-service` (Port 5002) 
- `car-dealer-transaction-service` (Port 5003)
- `car-dealer-postgres` (Port 5433)
- `car-dealer-mongodb` (Port 27018)

### 3. Access APIs

- User Management: http://localhost:5001/swagger
- Vehicle Service: http://localhost:5002/swagger
- Transactions: http://localhost:5003/swagger

## Database Seeding

### Automatic Seeding
The system automatically creates sample data on startup:
- Admin user: `admin` / `Admin123!`
- Customer user: `johndoe` / `Customer123!`
- 10+ sample vehicles

### Quick Test Setup (Recommended)

```bash
./seed-database.sh
```

This script provides:
- Pre-funded customer wallets ($100K+ balances)
- Valid JWT tokens (bypasses OTP for testing)
- Ready-to-use curl commands
- Vehicle IDs for testing

See [SEED_SCRIPT_README.md](SEED_SCRIPT_README.md) for details.

## API Usage

### User Registration
```bash
curl -X POST http://localhost:5001/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com", 
    "password": "Test123!",
    "role": 1
  }'
```

### Vehicle Browse
```bash
curl "http://localhost:5002/api/v1/vehicles?page=1&pageSize=10"
```

### Purchase Vehicle
```bash
curl -X POST "http://localhost:5003/api/v1/purchase/vehicles/{vehicleId}" \
  -H "Authorization: Bearer {jwt-token}"
```

## OTP Authentication

Protected operations require OTP verification:
- User registration/login
- Vehicle purchases
- Vehicle updates (admin)

OTP codes appear in service console logs:
```bash
docker logs car-dealer-user-service | grep "OTP"
```

## Configuration

### Database Connections
- **PostgreSQL**: `localhost:5433` (user: `cardealer`, password: `cardealer123`)
- **MongoDB**: `localhost:27018` (user: `admin`, password: `admin123`)

### Service Ports
- UserManagement: 5001
- Vehicle: 5002  
- Transactions: 5003

## Troubleshooting

### View Logs
```bash
docker-compose logs -f [service-name]
```

### Reset Everything
```bash
docker-compose down -v
docker-compose up --build -d
```

### Common Issues
- Services not ready: Wait 30 seconds after startup
- OTP codes: Check service logs with `grep "OTP"`
- Database issues: Verify containers are healthy with `docker-compose ps`