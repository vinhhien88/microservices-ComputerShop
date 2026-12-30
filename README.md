# 🖥️ ComputerShop — Monolith to Microservices

> A PC hardware store whose backend I split from one Spring Boot application into an API gateway and five services, each with its own database.

![Demo](images/demo.gif)

## Overview

ComputerShop covers buying a PC online: finding and comparing components, building a compatible PC, ordering, paying and after-sales. It started as one application on one shared database, so every part was tied to the others.

- **Phase 1 (Jan–Mar 2026):** the team built the Spring Boot monolith.
- **Phase 2 (May–Jul 2026):** I split it into a gateway and five services. The most tightly coupled parts stay in the original application.

## Links

- Source code (Backend - Microservices): https://github.com/MSS301-Microservice/ComputerShop_BE
- Source code (Frontend): https://github.com/MSS301-Microservice/ComputerShop_FE
- Source code (Backend - Monolith): https://github.com/ComputerShop-vn/ComputerShop_BE

## 📸 Demo

[▶️ Short demo (38 seconds)](demo/demo.mp4) · [Full demo on YouTube](https://youtu.be/C4sCJQyqjFY)

| Home page | Featured PC |
| --- | --- |
| ![Home page](images/home.webp) | ![Featured PC](images/featured-pc.webp) |
| **Product page** | **Component catalog** |
| ![Product page](images/product.webp) | ![Component catalog](images/catalog.webp) |

Screens were recorded locally with sample data.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5, Spring MVC, Spring Cloud Gateway (WebFlux), Spring Security, OAuth2 Resource Server, Spring Data JPA, Spring Mail, Spring WebSocket/STOMP, Springdoc OpenAPI, Maven |
| Frontend | React 19, TypeScript, Vite, React Router, Recharts, Motion, SockJS, STOMP.js |
| Database | Microsoft SQL Server |
| Integrations | Google Sign-In, Cloudinary, VNPay, SMTP email |
| DevOps / tooling | Docker, Docker Compose |

## Highlights

- **Gateway-based microservices migration:** decomposed the original backend into an API Gateway plus five extracted domain services (Identity, Catalog, Cart, PC Builder, and Order) while retaining the remaining domains in the monolith; the current topology contains **7 Spring Boot applications**.
- **Database-per-service ownership:** the extracted services own **five dedicated SQL Server databases**; the remnant monolith retains its own database, for **six databases** in the current architecture.
- **Secure cross-service design:** HS512 JWT authentication is validated by each service, while internal REST calls use a separate `X-Internal-Api-Key` boundary. The gateway intentionally does not expose `/internal/**` endpoints.
- **Custom PC builder:** stores builds and component selections, evaluates compatibility rules, and returns compatible component variants and filtering hints before checkout.
- **Order orchestration:** coordinates Cart, Catalog, Promotion, and Payment services; reserves inventory, snapshots product details into order items, supports COD and VNPay payment flows, including installment schedules.
- **Commerce features:** Google sign-in, email OTP registration and password recovery, Cloudinary product-media management, real-time customer–staff chat via STOMP/WebSocket, reporting with Excel export, and pagination across administrative catalog/content workflows.

## Architecture

```mermaid
flowchart TD
    Client[React web app] --> GW[API Gateway :8888]
    GW --> U[user-service :8081]
    GW --> C[catalog-service :8082]
    GW --> K[cart-service :8083]
    GW --> P[pcbuilder-service :8084]
    GW --> O[order-service :8085]
    GW --> M[remaining monolith :8080]
    U --> UD[(User DB)]
    C --> CD[(Catalog DB)]
    K --> KD[(Cart DB)]
    P --> PD[(PC Build DB)]
    O --> OD[(Order DB)]
    M --> MD[(Main DB)]
    O -.->|internal REST| U
    O -.->|internal REST| C
    O -.->|internal REST| K
    O -.->|internal REST| M
```

The gateway is the single public entry point and attaches a correlation ID to every request. Services call each other over internal REST with an `X-Internal-Api-Key` header, and the gateway does not expose `/internal/**`.

### Order status

An order can only move forward, and can be cancelled only before processing starts.

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> CONFIRMED
    CONFIRMED --> PROCESSING
    PROCESSING --> SHIPPED
    SHIPPED --> DELIVERED
    PENDING --> CANCELLED
    CONFIRMED --> CANCELLED
    DELIVERED --> [*]
    CANCELLED --> [*]
```

## My Role

**Backend Developer — Microservices Migration (Phase 2) & Monolith Modules (Phase 1)**

**Phase 2: microservices migration (individual work)**

- Independently split the team's Spring Boot monolith into an API Gateway and five domain services (user, catalog, cart, PC builder, order), defining service boundaries and a dedicated SQL Server database for each service.
- Configured Spring Cloud Gateway routing as the single public entry point, plus a global filter that attaches a correlation ID to every request for log tracing.
- Secured service boundaries with JWT validation in each service and an `X-Internal-Api-Key` header for internal service-to-service REST calls.

**Phase 1: team monolith (my modules, verifiable in the Git history under `vinhhien88`)**

- Real-time customer–staff chat with STOMP/WebSocket.
- Email OTP verification at registration.
- Role-based authorization updates.
- CRUD modules for product attributes, promotions, and blogs.
- Pagination across the web application.

**Built by teammates in Phase 1:** VNPay payments and installments, Cloudinary media storage, Google sign-in, reporting/Excel export, and the PC-builder compatibility logic. In Phase 2, I moved these domains into the new service boundaries or kept them in the remnant monolith.

**The hardest part** was cutting the links between orders, carts and products once they no longer shared a database. An order now stores the name, SKU and price at purchase, and asks other services for the rest.

## Project Scale

The current backend source contains:

- **7** Spring Boot applications: one API Gateway, five extracted domain services, and the remnant monolith
- **6** SQL Server databases in the current service topology
- **28** controller classes and **142** REST API mappings
- **28** JPA entity classes
- **26** service interfaces with **26** corresponding service implementations
