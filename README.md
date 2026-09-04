# ECA Library - API Gateway

Unified entry point and intelligent routing proxy for the **Educational Campus Academy (ECA) Library Management System**.

---

## 📌 Student & Project Mandatory Information
- **Student Name:** Thrishal Weerasooriya
- **Student Number:** [Your Student ID / e.g. GDSE-XX-XXXX]
- **Slack Handle:** [Your Slack Handle / e.g. @thrishal] *(Optional)*
- **GCP Project ID:** eca-library-management-system *(Replace with your exact GCP Project ID)*

---

## 📖 Project Description
The **API Gateway** acts as the single unified HTTP boundary for all external traffic (such as the Next.js frontend web application) entering the backend microservices ecosystem. Built on **Spring Cloud Gateway**, it handles non-blocking request routing, cross-origin resource sharing (CORS), and service discovery integration.

### Key Features
- **Centralized Routing:** Seamlessly routes API calls to backend services registered on Eureka:
  - `/api/v1/customers/**` ➔ `lb://CUSTOMER-SERVICE`
  - `/api/v1/books/**` ➔ `lb://BOOK-SERVICE`
  - `/api/v1/records/**` ➔ `lb://RECORD-SERVICE`
- **Global CORS Configuration:** Allows cross-origin requests from the web frontend (supporting all HTTP methods: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `OPTIONS`).
- **Load Balancing (`lb://`):** Leverages Spring Cloud LoadBalancer to distribute requests across scaled microservice instances.

---

## 🛠️ Technology Stack
- **Language:** Java 25 / 17
- **Framework:** Spring Boot 3.x
- **Platform Technology:** Spring Cloud Gateway (`spring-cloud-starter-gateway`)
- **Service Discovery:** Spring Cloud Netflix Eureka Client (`spring-cloud-starter-netflix-eureka-client`)
- **Configuration Client:** Spring Cloud Config Client (`spring-cloud-starter-config`)
- **Build Tool:** Apache Maven
- **Default Port:** `7000`

---

## 🚦 Route Mappings

| Route ID | Predicate Path | Target Service |
|---|---|---|
| `customer-service` | `/api/v1/customers/**` | `lb://CUSTOMER-SERVICE` |
| `book-service` | `/api/v1/books/**` | `lb://BOOK-SERVICE` |
| `record-service` | `/api/v1/records/**` | `lb://RECORD-SERVICE` |

---

## 🚀 Setup & Getting Started Instructions

### Prerequisites
- JDK 17 or JDK 25 installed
- Apache Maven 3.8+ installed
- Config Server running on port `9000`
- Service Registry running on port `9001`
- Domain microservices running on ports `8000`, `8001`, `8002`

### Build the Artifact
```bash
mvn clean package -DskipTests
```

### Run Locally (Maven)
```bash
mvn spring-boot:run
```

### Run Executable JAR
```bash
java -jar target/api-gateway-1.0.0.jar
```

### Run with PM2 (GCP VM Deployment)
```bash
pm2 start target/api-gateway-1.0.0.jar --name "api-gateway"
```

### Testing Gateway Routing
```bash
# Test customer route through gateway:
curl http://localhost:7000/api/v1/customers

# Test book catalog route through gateway:
curl http://localhost:7000/api/v1/books

# Test borrow record route through gateway:
curl http://localhost:7000/api/v1/records
```
