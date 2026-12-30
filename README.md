# SaaS Ticketing & Event Management Platform

High-level architecture and API specification for a multi-tenant ticketing and event management platform.

The application source code is maintained in a private repository. This public repository contains only the high-level system design, Architectural Decision Records (ADRs), and the OpenAPI 3.0 contract.

## Tech Stack

- **Backend:** Java, Spring Boot, Spring Security, Spring Data JPA / Hibernate, Flyway
- **Database:** PostgreSQL (Schema-per-Tenant isolation)
- **Frontend & Mobile:** React, iOS scanner client
- **API & Testing:** OpenAPI 3.0 (Swagger UI), JUnit 5, Mockito, Postman / Newman CLI

## Architecture Overview

### Multi-Tenant Schema Isolation

Tenant data isolation is handled at the PostgreSQL schema level (`Schema-per-Tenant`) rather than row-level filtering with discriminator columns.

```mermaid
flowchart TD
    subgraph Ingestion["Ingestion Layer"]
        Req["HTTP Request"] --> JWT["JWT Cookie (tenant claim)"]
    end

    subgraph Backend["Spring Boot Backend"]
        AuthFilter["AuthenticationFilter"]
        TenantContext["TenantRoutingContext (ThreadLocal)"]
        RoutingProvider["MultiTenantConnectionProvider"]

        JWT --> AuthFilter
        AuthFilter -->|"Set tenant context"| TenantContext
        TenantContext --> RoutingProvider
    end

    subgraph PostgreSQL["PostgreSQL"]
        Shared[("Shared metadata schema\nOperator accounts, tenant metadata")]
        TenantA[("Schema: tenant_acme\nEvents, products, addons, skins")]
        TenantB[("Schema: tenant_festival\nEvents, products, addons, skins")]
    end

    RoutingProvider -->|"SET search_path TO tenant_acme"| TenantA
    RoutingProvider -->|"SET search_path TO tenant_festival"| TenantB
```

See [docs/architecture/multi-tenancy-architecture.md](docs/architecture/multi-tenancy-architecture.md).

### Request & Authentication Pipeline

Authentication uses `HttpOnly` cookies, CSRF header validation, and client-side Web Locks API refresh serialization to avoid concurrent refresh-token race conditions across browser tabs.

```mermaid
sequenceDiagram
    autonumber
    actor Browser as Browser Client
    participant Nginx as Reverse Proxy
    participant SpringSec as Spring Security
    participant LockAPI as Web Locks API (Client)

    Browser->>Nginx: Request with HttpOnly cookies + custom CSRF header
    Nginx->>Nginx: Apply security headers (CSP, HSTS, X-Frame-Options)
    Nginx->>SpringSec: Proxy to backend service
    SpringSec->>SpringSec: Verify JWT & populate SecurityContext
    SpringSec-->>Browser: 200 OK (JSON)

    alt Token Expired (401)
        Browser->>LockAPI: navigator.locks.request(...)
        Note over LockAPI: Serializes refresh across tabs
        LockAPI->>SpringSec: POST /api/v1/auth/refresh
        SpringSec-->>Browser: Set-Cookie: Rotated Refresh Token & new JWT
    end
```

See [docs/architecture/security-pipeline.md](docs/architecture/security-pipeline.md).

### High-Level Domain Model

```mermaid
erDiagram
    EVENT ||--o| EVENT_PROFILE : "assigned to"
    EVENT ||--o{ ADDON : "hosts direct addons"
    EVENT_PROFILE ||--|{ PRODUCT : "groups"
    PRODUCT }o--|| PRODUCT_PROFILE : "governed by"
    PRODUCT_PROFILE ||--o| SKIN : "renders with"
    PRODUCT ||--o{ ADDON : "offers"
```

See [docs/architecture/domain-model-erd.md](docs/architecture/domain-model-erd.md).

## Architectural Decision Records

- [ADR-001: Schema-per-Tenant Multi-Tenancy Strategy](docs/adr/ADR-001-multi-tenancy-schema-isolation.md)
- [ADR-002: Financial-Grade Soft Delete & Hibernate Foreign Key Handling](docs/adr/ADR-002-financial-soft-delete-hibernate.md)
- [ADR-003: OWASP ASVS Compliance & Session Security Lifecycle](docs/adr/ADR-003-owasp-asvs-security-controls.md)

## API Specification

- **Interactive Swagger UI (GitHub Pages):** https://jasperbta.github.io/saas-ticketing-event-management/
- **OpenAPI 3.0 Spec:** [docs/openapi/openapi.yaml](docs/openapi/openapi.yaml)
