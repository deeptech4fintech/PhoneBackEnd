# PhonePe Wallet Backend - Mini UPI Wallet Simulation

A simple Spring Boot backend application for B.Tech students demonstrating core digital wallet and UPI operations.

## Features

### 1. User Module
- User registration (name, phone number, UPI ID, PIN)
- Login with phone number and PIN
- View user profile

### 2. Wallet Module
- Automatic wallet creation on registration
- Add money to wallet (dummy operation)
- View wallet balance

### 3. Transaction Module (Core Logic)
- **Validate sender & receiver UPI IDs**
- **Check sender wallet balance**
- **Deduct amount from sender**
- **Add amount to receiver**
- **Save transaction record**
- Prevent self-transfers

### 4. Transaction History
- View sent and received transactions
- Display date, amount, and status

## Tech Stack

- **Java 17+**
- **Spring Boot 3.2.0**
- **Spring Data JPA**
- **Hibernate**
- **H2 Database** (in-memory)
- **Maven**
- **Lombok**
- **REST APIs**
- **Swagger/OpenAPI 3.0** (API Documentation)

## Project Structure

```
src/main/java/com/phonepe/
├── PhonePeWalletApplication.java    # Main application class
├── config/
│   └── SwaggerConfig.java           # Swagger/OpenAPI configuration
├── controller/
│   ├── UserController.java          # User endpoints
│   ├── WalletController.java        # Wallet endpoints
│   └── TransactionController.java   # Transaction endpoints
├── service/
│   ├── UserService.java             # User business logic
│   ├── WalletService.java           # Wallet business logic
│   └── TransactionService.java      # Transaction core logic
├── repository/
│   ├── UserRepository.java          # User data access
│   ├── WalletRepository.java        # Wallet data access
│   └── TransactionRepository.java   # Transaction data access
├── entity/
│   ├── User.java                    # User entity
│   ├── Wallet.java                  # Wallet entity
│   └── Transaction.java             # Transaction entity
└── dto/
    ├── UserRegistrationRequest.java
    ├── LoginRequest.java
    ├── AddMoneyRequest.java
    ├── SendMoneyRequest.java
    ├── WalletResponse.java
    ├── TransactionResponse.java
    └── ApiResponse.java
```

## REST API Endpoints

### User APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users/register` | Register new user |
| POST | `/api/users/login` | Login user |
| GET | `/api/users/profile/{upiId}` | Get user profile |

### Wallet APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/wallet/{upiId}` | Get wallet balance |
| POST | `/api/wallet/add` | Add money to wallet |

### Transaction APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/transaction/send` | Send money |
| GET | `/api/transaction/history/{upiId}` | Get transaction history |

## Setup and Run

### Prerequisites
- Java 17 or higher
- Maven 3.6+

### Steps

1. **Clone or navigate to the project directory**
   ```bash
   cd phonepay-back-end
   ```

2. **Build the project**
   ```bash
   mvn clean install
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

4. **Access the application**
   - API Base URL: `http://localhost:8080/api`
   - **Swagger UI: `http://localhost:8080/swagger-ui.html`** 📚
   - API Docs (JSON): `http://localhost:8080/v3/api-docs`
   - H2 Console: `http://localhost:8080/h2-console`
     - JDBC URL: `jdbc:h2:mem:phonepay_db`
     - Username: `sa`
     - Password: (leave blank)

## 📚 Swagger API Documentation

This project includes **Swagger UI** for interactive API documentation. Students can:

- **View all available endpoints** with descriptions
- **Test APIs directly** from the browser
- **See request/response examples** for each endpoint
- **Understand API contracts** without reading code

### Access Swagger UI
Open your browser and navigate to: **`http://localhost:8080/swagger-ui.html`**

### Features
- 🎯 **Interactive API Testing** - Try out all endpoints with real data
- 📖 **Automatic Documentation** - Auto-generated from code annotations
- 🔍 **Request/Response Schemas** - See exact data structures
- ✅ **Validation Rules** - View field constraints and requirements

## API Usage Examples

> **💡 Tip for Students**: Use Swagger UI at `http://localhost:8080/swagger-ui.html` for easier testing!

### 1. Register User
```bash
POST http://localhost:8080/api/users/register
Content-Type: application/json

{
  "name": "John Doe",
  "phoneNumber": "9876543210",
  "upiId": "john@paytm",
  "pin": "1234"
}
```

### 2. Login
```bash
POST http://localhost:8080/api/users/login
Content-Type: application/json

{
  "phoneNumber": "9876543210",
  "pin": "1234"
}
```

### 3. Add Money to Wallet
```bash
POST http://localhost:8080/api/wallet/add
Content-Type: application/json

{
  "upiId": "john@paytm",
  "amount": 1000
}
```

### 4. Send Money (Core Transaction Logic)
```bash
POST http://localhost:8080/api/transaction/send
Content-Type: application/json

{
  "senderUpi": "john@paytm",
  "receiverUpi": "jane@paytm",
  "amount": 500
}
```

### 5. Get Wallet Balance
```bash
GET http://localhost:8080/api/wallet/john@paytm
```

### 6. Get Transaction History
```bash
GET http://localhost:8080/api/transaction/history/john@paytm
```

## Transaction Logic Implementation

The core transaction logic in `TransactionService.java` implements:

1. **Validate Sender UPI ID** - Checks if sender exists in the database
2. **Validate Receiver UPI ID** - Checks if receiver exists in the database
3. **Check Sender Balance** - Ensures sufficient funds are available
4. **Deduct from Sender** - Subtracts amount from sender's wallet
5. **Add to Receiver** - Adds amount to receiver's wallet
6. **Save Transaction Record** - Stores transaction with status (SUCCESS/FAILED)

All operations are wrapped in a `@Transactional` annotation to ensure atomicity.

## Database Schema

### Users Table
- id (Primary Key)
- name
- phone_number (Unique)
- upi_id (Unique)
- pin

### Wallets Table
- id (Primary Key)
- user_id (Foreign Key)
- balance

### Transactions Table
- id (Primary Key)
- sender_upi
- receiver_upi
- amount
- date
- status (SUCCESS, FAILED, PENDING)

## Learning Objectives

This project helps B.Tech students understand:
- Spring Boot application structure
- RESTful API design
- JPA/Hibernate ORM
- Transaction management
- Database relationships
- Input validation
- Error handling
- Service layer pattern
- **API documentation with Swagger/OpenAPI**

## Notes for Students

- **Security**: PIN is stored as plain text for simplicity. In production, use BCrypt or similar hashing.
- **Database**: Using H2 in-memory database. Data is lost on restart. For production, use MySQL/PostgreSQL.
- **Validation**: Basic validation is implemented. Enhance as needed.
- **Error Handling**: Simple exception handling. Consider implementing global exception handler.
- **Testing**: Add unit and integration tests for practice.

## Future Enhancements

- Add JWT authentication
- Implement password hashing (BCrypt)
- Add transaction limits
- Implement request money feature
- Add QR code generation for UPI
- Create transaction receipts
- Add email/SMS notifications
- Implement refund functionality

## License

This is an educational project for B.Tech students.

---

**Happy Learning! 🎓**
