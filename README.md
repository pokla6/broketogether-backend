# Broke Together - Backend API

Backend REST API for Broke Together, a collaborative household expense sharing mobile app.

## Tech Stack

- Java 17
- Spring Boot 3.2
- PostgreSQL
- Spring Security (JWT)
- Spring Data JPA
- Maven

## Getting Started

### Prerequisites

- JDK 17 or higher
- PostgreSQL 14+
- Maven 3.8+ (or use included wrapper)

### Setup

1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/broketogether-backend.git
cd broketogether-backend
```

2. Create PostgreSQL database
```sql
CREATE DATABASE broketogether_db;
```

3. Configure database (see application.properties)

4. Run the application
```bash
./mvnw spring-boot:run
```

API will be available at `http://localhost:8080`

## Project Structure
```
src/main/java/com/broketogether/api/
├── config/         # Configuration classes
├── entity/         # JPA entities
├── repository/     # Data access layer
├── service/        # Business logic
├── dto/            # Data transfer objects
├── controller/     # REST endpoints
├── security/       # Authentication & authorization
├── exception/      # Error handling
└── mapper/         # Entity-DTO mapping
```

## API Documentation

Once running, visit: `http://localhost:8080/swagger-ui.html`

## License

MIT License - see LICENSE file
```

---

### Step 6: Create Package Structure

**In IntelliJ or your IDE, create these packages:**
```
src/main/java/com/broketogether/api/
├── config/
├── entity/
├── repository/
├── service/
├── dto/
│   ├── request/
│   └── response/
├── controller/
├── security/
├── exception/
└── mapper/
