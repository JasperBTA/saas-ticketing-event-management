# Core Domain Model (Conceptual Overview)

The **SaaS Ticketing & Event Management platform** separates the concept of a **Physical Event**, a **Ticket Product**, and a **Visual Ticket Template (Skin)** into decoupled, composable entities.

## Conceptual Entity-Relationship Diagram

```mermaid
erDiagram
    EVENT ||--o| EVENT_PROFILE : "assigned to"
    EVENT ||--o{ ADDON : "hosts direct addons"
    EVENT_PROFILE ||--|{ PRODUCT : "groups"
    PRODUCT }o--|| PRODUCT_PROFILE : "governed by"
    PRODUCT_PROFILE ||--o| SKIN : "renders with"
    PRODUCT ||--o{ ADDON : "offers"
    ROLE ||--|| PERMISSION : "defines"
```

*(Internal column definitions, data types, join tables, and permission flag matrices are intentionally omitted from this public design overview.)*

## Architectural Design Highlights

1. **Decoupled Ticket Profiles (`EventProfile` & `ProductProfile`):**
   - Products are not hard-wired directly to single events. Instead, an `EventProfile` groups multiple ticket products that can be reused across recurring event series.
   - A `ProductProfile` decouples the commercial configuration of a ticket from its graphical representation (`Skin`).
2. **Financial Soft Delete:**
   - Commercial entities linked to historical transactions use non-destructive soft deletion to preserve audit and accounting integrity.
3. **Resilient ORM Associations:**
   - Historical references to archived records are handled gracefully at the ORM boundary to avoid cascading entity-hydration errors.
