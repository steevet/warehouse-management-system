# Warehouse Management System

![Java](https://img.shields.io/badge/Java-8%2B-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Maven](https://img.shields.io/badge/Apache%20Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Java%20Swing-5382A1?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Client%20Server-555?style=flat-square)

## Overview

A Java desktop application that models warehouse inventory management and product ordering through a client-server architecture. The system separates the customer ordering interface from the warehouse administration interface, using HTTP communication, background request processing and SQLite persistence to coordinate inventory operations.

The project explores object-oriented software design, concurrency, database integration and modular application architecture through a practical warehouse management use case.

## Features

| Feature | Description |
| --- | --- |
| Administrator login | Validates administrator credentials against a local SQLite database before starting the warehouse server. |
| Product ordering | Allows customers to select products and quantities through a dedicated desktop interface. |
| Inventory management | Checks stock availability and updates stored inventory quantities when orders are processed. |
| Pricing strategies | Selects product-specific pricing and discount rules through a common strategy interface. |
| Inventory dashboard | Displays product quantities using bar charts and textual reports, with a three-second refresh timer. |
| Order feedback | Displays order details and server responses in the client interface. |
| Background processing | Uses a producer-consumer queue to separate incoming HTTP requests from order processing. |
| Restocking model | Includes product-state factories, state transitions and a low-stock replenishment routine for future integration. |

## System Architecture

```mermaid
flowchart TD
    A[Product Ordering Client - Swing] --> B[Client HTTP Layer]
    B -->|GET /makeorder| C[Java HTTP Server - Port 8000]
    C --> D[Producer]
    D --> E[BlockingQueue]
    E --> F[Consumer Thread]
    F --> G[Order Processing]
    G --> H[Pricing Strategy]
    G --> I[Product Database Access - JDBC]
    H --> I
    I --> J[(products.db)]
    F -->|HTTP response| B
    K[Administrator Login - Swing] --> L[Authentication Proxy]
    L --> M[(credentials.db)]
    K -->|Successful login| C
    K -->|Successful login| N[Warehouse Dashboard]
    N --> I
```

The client submits an order containing the product name, quantity and timestamp. The HTTP server places the request into a `LinkedBlockingQueue`, and a dedicated consumer thread processes it. The order controller checks inventory constraints, selects a pricing strategy and updates stock through JDBC. The server returns an order response to the client, while the warehouse dashboard periodically queries inventory data.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java | Application logic, networking and concurrency |
| Java Swing / AWT | Desktop interfaces for customers and administrators |
| Java HTTP Server / HttpURLConnection | Client-server communication |
| SQLite / SQLite JDBC 3.44.1.0 | Local database storage and access |
| JFreeChart 1.5.0 | Inventory visualization |
| Java Concurrent Utilities | Blocking queues, background processing and executor management |
| Apache Maven | Dependency management |
| Eclipse IDE | Original project configuration (Java 8 compliance) |

## Software Design Patterns

| Pattern | Implementation | Purpose |
| --- | --- | --- |
| Singleton | `Client`, `ProductDatabase`, `WarehouseServerUI` | Provides shared instances of application components. |
| Strategy | `IPricingStrategy`, `PricingStrategy001`, `PricingStrategy002` | Separates pricing algorithms from order processing. |
| Proxy | `IAuthentication`, `AuthenticationProxy`, `Authentication` | Provides an intermediary for administrator authentication. |
| Factory | `ProductStateFactory`, `LowStateFactory`, `RestockingStateFactory` | Encapsulates creation of product-state objects. |
| State | `State`, `RestockingToFulfillOrder`, `RestockingFulfilled` | Models restocking-related state transitions. |
| Producer-Consumer | `Producer`, `Consumer`, `BlockingQueue` | Decouples request reception from processing. |

The server also separates model, controller and view responsibilities into dedicated packages, following an MVC-inspired organization.

## Project Structure

```text
warehouse-management-system/
└── WMS/
    ├── Client/
    │   ├── pom.xml
    │   └── src/main/java/client/
    │       ├── Client.java
    │       └── ProductOrderingClientUI.java
    └── Server/
        ├── pom.xml
        ├── credentials.db
        ├── products.db
        └── src/main/java/
            ├── admin/                 # Login and application startup
            ├── frontend/              # HTTP server
            ├── middleware/            # Request queue and processing
            ├── controller/            # Orders, pricing and restocking
            ├── model/                 # Database access and product models
            ├── productFactoryModule/  # Product-state factories
            ├── productState/          # Product-state implementations
            └── viewer/                # Warehouse dashboard
```

## Getting Started

### Prerequisites

- JDK 8 or a compatible newer JDK
- Apache Maven, or an IDE with Maven integration (such as Eclipse or IntelliJ IDEA)
- A desktop environment capable of displaying Swing windows
- Port `8000` available on the local machine

### 1. Clone the repository

```bash
git clone https://github.com/steevet/warehouse-management-system.git
cd warehouse-management-system
```

### 2. Import the applications

Import `WMS/Server` and `WMS/Client` as separate existing Maven projects in your IDE. Allow Maven to resolve the dependencies defined in their respective `pom.xml` files. The original Eclipse configuration targets Java 8; if using a newer JDK, ensure the compiler source and target settings are compatible.

### 3. Start the warehouse server

Run the following main class from the **Server** project:

```text
admin.LoginPageUI
```

Set the working directory to `WMS/Server` so the application can locate `credentials.db` and `products.db`. Sign in using an authorized local demonstration administrator account. The application reads the `admins` table for authentication. Do not publish real credentials; use a sanitized local database for demonstrations.

After successful authentication, the HTTP server starts on port `8000` and opens the warehouse dashboard.

### 4. Start the ordering client

Run the following main class from the **Client** project:

```text
client.ProductOrderingClientUI
```

The client connects to `http://localhost:8000`. Select a product, choose a quantity between 1 and 100, and click **Choose** to submit an order. Review the server response in the order details panel and observe the warehouse dashboard.

## HTTP Interface

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/makeorder` | Processes a product order and updates inventory. |

| Query parameter | Type | Description |
| --- | --- | --- |
| `product` | String | Product name, such as `Laptop` |
| `quantity` | Integer | Requested number of units |
| `timestamp` | ISO local date-time | Client-generated order timestamp |

Example request (with the local server running):

```bash
curl 'http://localhost:8000/makeorder?product=Laptop&quantity=1&timestamp=2026-01-01T10:00:00'
```

The current implementation uses a GET request that modifies inventory. This is a demonstration interface, not a production REST API; repeated requests may change stock again.

## Database Design

The server uses two SQLite databases:

| Database | Table | Purpose |
| --- | --- | --- |
| `credentials.db` | `admins` | Administrator authentication |
| `products.db` | `items` | Product names, current stock, unit prices, stock targets, restock schedule and pricing strategy identifiers |
| `products.db` | `orders` | Existing order data queried by the last-order model |

The current order-processing path updates `items.current_stock` but does not insert a new record into `orders`. Complete order-history persistence is a future enhancement.

## Manual Verification

With disposable demonstration data, verify that:

- Both desktop applications launch and communicate after administrator login.
- An order within available inventory produces a response and reduces stored stock.
- An order exceeding available stock is rejected by the server.
- Inventory charts and reports refresh after stock changes.

These are suggested manual checks, not a claim of passing automated tests. No automated test suite is included in the supplied project.

## Future Improvements

- Correct pricing and dashboard calculation issues and ensure each order is submitted exactly once.
- Use POST for order creation, add robust input validation and improve HTTP error handling.
- Persist orders and stock updates atomically using database transactions.
- Replace plaintext credential comparison with password hashing and protect order endpoints.
- Integrate the restocking routine into the inventory workflow.
- Add JUnit tests, Maven compiler configuration and GitHub Actions CI.
- Remove generated build outputs and operating-system metadata from version control.

## Project Status

Educational software engineering project demonstrating desktop application development, client-server communication, design patterns and database-backed inventory processing. The current implementation is a prototype intended for local development and demonstration, not production deployment.

## Author

[Steeve Toussaint](https://github.com/steevet)
