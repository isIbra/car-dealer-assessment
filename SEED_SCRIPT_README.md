# Database Seeding Script

## Overview
The `seed-database.sh` script provides comprehensive database seeding for all three microservices with linked data and generates valid JWT tokens for immediate testing.

## Features
✅ **Automated User Registration** - Creates admin and customer accounts  
✅ **JWT Token Generation** - Generates valid 1-hour tokens without OTP  
✅ **Cross-Service Wallet Creation** - Links users with their wallets  
✅ **Initial Balance Funding** - Adds test funds to customer wallets  
✅ **Vehicle Data Verification** - Confirms vehicle inventory is populated  
✅ **Comprehensive Test Output** - Provides ready-to-use curl commands  

## Prerequisites
- Docker and Docker Compose (services must be running)
- `curl` command-line tool
- `jq` for JSON parsing (optional, auto-installed on macOS)
- `openssl` for JWT signing

## Usage

### 1. Start Services First
```bash
docker-compose up --build -d
```

### 2. Run Seeding Script
```bash
./seed-database.sh
```

## What the Script Does

### 🔐 User Accounts Created
| Username     | Password     | Email                     | Role     | Wallet Balance |
|-------------|-------------|---------------------------|----------|----------------|
| admin       | Admin123!   | admin@cardealership.com   | Admin    | $0.00          |
| johndoe     | Customer123!| john.doe@example.com      | Customer | $100,000.00    |
| testcustomer| Test123!    | test@example.com          | Customer | $75,000.00     |

### 💳 Wallet Setup
- **Admin**: DealerRevenueWallet (ID: auto-generated)
- **johndoe**: CustomerWallet with $100,000 initial balance
- **testcustomer**: CustomerWallet with $75,000 initial balance

### 🚗 Vehicle Data
- Verifies 10+ vehicles are loaded from existing seeding
- Extracts sample vehicle IDs for testing
- Confirms vehicle availability status

### 🔑 JWT Tokens
- Generates valid 1-hour JWT tokens
- Uses correct shared secret from docker-compose.yml
- Includes proper claims (user ID, role, email)
- No OTP verification required

## Output Example
```
🎯 COMPLETE TEST DATA SUMMARY
================================

👥 USER ACCOUNTS:
┌─────────────────┬──────────────┬───────────────────────────┬──────────┐
│ Username        │ Password     │ Email                     │ Role     │
├─────────────────┼──────────────┼───────────────────────────┼──────────┤
│ admin           │ Admin123!    │ admin@cardealership.com   │ Admin    │
│ johndoe         │ Customer123! │ john.doe@example.com      │ Customer │
│ testcustomer    │ Test123!     │ test@example.com          │ Customer │
└─────────────────┴──────────────┴───────────────────────────┴──────────┘

🔑 JWT TOKENS (Valid for 1 hour):
[Full JWT tokens provided for immediate use]

📋 QUICK TEST COMMANDS:
[Ready-to-execute curl commands with embedded tokens]
```

## Ready-to-Use Test Commands

The script outputs immediate test commands:

### List Vehicles
```bash
curl "http://localhost:5002/api/v1/vehicles?page=1&pageSize=10"
```

### Check Wallet Balance
```bash
curl "http://localhost:5003/api/v1/wallets/USER_ID/balance" \
  -H "Authorization: Bearer [GENERATED_TOKEN]"
```

### Purchase Vehicle
```bash
curl -X POST "http://localhost:5003/api/v1/purchase/vehicles/VEHICLE_ID" \
  -H "Authorization: Bearer [CUSTOMER_TOKEN]"
```

## Token Details

### JWT Structure
- **Algorithm**: HS256 
- **Secret**: `4642E668AE48B2146694D72531446ABC` (from docker-compose)
- **Issuer**: `CarDealerUserService`
- **Audience**: `CarDealerClients`
- **Expiry**: 1 hour from generation

### Claims Included
```json
{
  "sub": "user-guid",
  "unique_name": "username", 
  "email": "user@email.com",
  "role": "Customer|Admin",
  "iss": "CarDealerUserService",
  "aud": "CarDealerClients",
  "iat": 1234567890,
  "exp": 1234571490
}
```

## Troubleshooting

### Services Not Ready
```bash
# Check service status
docker-compose ps

# View service logs
docker-compose logs -f user-service
```

### Token Expired
```bash
# Re-run script to get fresh tokens
./seed-database.sh
```

### Wallet Issues
```bash
# Check wallet endpoints manually
curl "http://localhost:5003/api/v1/wallets" \
  -H "Authorization: Bearer [ADMIN_TOKEN]"
```

### Reset Everything
```bash
# Complete reset
docker-compose down -v
docker-compose up --build -d
./seed-database.sh
```

## API Documentation
- User Management: http://localhost:5001/swagger
- Vehicle Service: http://localhost:5002/swagger  
- Transaction Service: http://localhost:5003/swagger

## Script Benefits
1. **No Manual Setup** - Fully automated seeding process
2. **Linked Data** - Consistent user IDs across all databases  
3. **Valid Tokens** - Immediate API testing without OTP flow
4. **Funded Wallets** - Ready for purchase testing
5. **Comprehensive Output** - All test data clearly presented
6. **Production-Safe** - Uses existing seeding mechanisms

The script eliminates manual database setup and provides immediate access to a fully functional testing environment with linked data across all three microservices.