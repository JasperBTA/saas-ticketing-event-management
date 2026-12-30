# ADR-001: Schema-per-Tenant Multi-Tenancy Strategy

## Status
Accepted

## Context
The SaaS Ticketing & Event Management platform is a multi-tenant platform where multiple distinct organizations (tenants) manage events, attendee records, ticket quotas, and financial transactions.

When designing the multi-tenant architecture in PostgreSQL with Spring Boot and Hibernate, three primary patterns were evaluated:
1. **Shared Database, Shared Schema (Discriminator Column):** All tenants share tables with a `tenant_id` column.
2. **Shared Database, Separate Schemas (Schema-per-Tenant):** All tenants share a database instance, but each has a distinct PostgreSQL schema with identical table definitions.
3. **Database-per-Tenant:** Each tenant has an independent database instance.

## Decision
We chose **Option 2: Schema-per-Tenant**.

### Technical Implementation:
- A shared metadata schema stores tenant metadata, operator accounts, and system configuration.
- Each tenant is assigned a dedicated PostgreSQL schema (e.g. `tenant_acme`, `tenant_demo`).
- Dynamic database migrations are managed via **Flyway**: on application bootstrap, migrations run against the shared schema, and dynamic discovery executes versioned tenant SQL migrations across all active tenant schemas.
- In the backend, the current tenant identifier is resolved from the verified authentication token claim in an `AuthenticationFilter` and stored in a thread-safe `TenantRoutingContext`.
- Hibernate sets the schema search path per transaction (`SET search_path TO tenant_schema`).

## Consequences

### Positive:
- **Reduced Risk of Cross-Tenant Data Leaks:** Queries resolve tables within the current tenant schema, so a missing `WHERE tenant_id = ?` clause does not expose another tenant's rows.
- **Cost Efficiency:** Hundreds of tenants can reside on a single managed PostgreSQL cluster without the overhead of multiple managed database instances.
- **Independent Tenant Backup & Archival:** Individual schemas can be dumped (`pg_dump -n tenant_schema`) or restored without affecting other tenants.

### Negative / Trade-offs:
- Flyway migrations must be programmatically coordinated across all schemas on startup.
- Connection pooling requires careful schema-path resetting before returning connections to the connection pool.
