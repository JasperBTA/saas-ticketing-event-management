# Multi-Tenant Architecture (Schema-per-Tenant)

The **SaaS Ticketing & Event Management platform** utilizes a **Schema-per-Tenant** multi-tenancy model on top of PostgreSQL. This approach provides strong schema-level data isolation between organizers without the operational overhead of provisioning separate database instances.

## Architectural Overview

```mermaid
flowchart TD
    subgraph ClientLayer["Client & Ingestion"]
        Req["HTTP Request"] --> AuthCookie["Session Cookie (with tenant claim)"]
    end

    subgraph SpringBoot["Spring Boot Backend"]
        AuthFilter["AuthenticationFilter"]
        TenantContext["TenantRoutingContext (ThreadLocal)"]
        FlywayEngine["Flyway Dynamic Migration Engine"]
        HibernateRouting["Hibernate Multi-Tenant Connection Provider"]

        AuthCookie --> AuthFilter
        AuthFilter -->|"Extract tenant (e.g. tenant_demo)"| TenantContext
        TenantContext --> HibernateRouting
    end

    subgraph PostgreSQL["PostgreSQL Database Engine"]
        subgraph SharedSchema["Shared Schema (Master Metadata)"]
            TenantMeta[("tenant_metadata")]
            OperatorAccounts[("operator_accounts")]
            SharedFlyway[("migration_history")]
        end

        subgraph TenantA["Schema: tenant_acme (Tenant A)"]
            TablesA[("events, products, addons, skins, roles")]
            FlywayA[("migration_history")]
        end

        subgraph TenantB["Schema: tenant_festival (Tenant B)"]
            TablesB[("events, products, addons, skins, roles")]
            FlywayB[("migration_history")]
        end
    end

    HibernateRouting -->|"SET search_path TO tenant_acme"| TenantA
    HibernateRouting -->|"SET search_path TO tenant_festival"| TenantB
    FlywayEngine -->|"Migrate shared metadata"| SharedSchema
    FlywayEngine -->|"Migrate dynamically"| TenantA
    FlywayEngine -->|"Migrate dynamically"| TenantB

    classDef spring fill:#2e7d32,stroke:#1b5e20,color:#fff;
    classDef db fill:#1565c0,stroke:#0d47a1,color:#fff;
    classDef client fill:#37474f,stroke:#263238,color:#fff;

    class AuthFilter,TenantContext,FlywayEngine,HibernateRouting spring;
    class TenantMeta,OperatorAccounts,SharedFlyway,TablesA,FlywayA,TablesB,FlywayB db;
    class Req,AuthCookie client;
```

## Key Engineering Highlights

1. **Schema-Level Isolation vs Discriminator Column:**
   - Instead of appending `WHERE tenant_id = ?` to every SQL query (which is prone to developer oversights and data leaks), PostgreSQL schemas isolate tables at the database catalog level.
2. **Automated Dynamic Schema Migrations:**
   - On application startup and upon provisioning a new organizer, Flyway executes versioned tenant SQL migrations dynamically across all registered schemas.
3. **Per-Transaction Schema Routing:**
   - Connection pools dynamically set the schema search path for the duration of the current transaction and reset it upon returning the connection to the pool.
