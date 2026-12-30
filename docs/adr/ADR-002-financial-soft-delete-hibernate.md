# ADR-002: Financial-Grade Soft Delete & Hibernate Foreign Key Handling

## Status
Accepted

## Context
In ticketing and financial platforms, physical deletion (`DELETE FROM table WHERE id = ?`) of commercial entities that have generated transactions, receipts, or access records causes regulatory, tax, and auditing violations.

However, applying standard Hibernate soft deletion (`@SQLDelete` + `@SQLRestriction("deleted_at IS NULL")`) introduces a common runtime failure in ORMs:
When traversing `@ManyToMany` or `@ManyToOne` relationships where the referenced entity has `deleted_at IS NOT NULL`, Hibernate defaults to throwing `EntityNotFoundException` because the reference exists in the join table or foreign key column but is filtered out by `@SQLRestriction`.

## Decision
1. **Business Enforcement:**
   - Commercial entities strictly forbid hard deletion once historical transactions or issuances exist, returning a conflict/forbidden domain error instead.
   - Removal delegates to soft deletion via Hibernate annotations:
     ```java
     @SQLDelete(sql = "UPDATE parent_entity SET deleted_at = NOW() WHERE id = ?")
     @SQLRestriction("deleted_at IS NULL")
     ```
2. **ORM Join Table Edge-Case Resolution:**
   - To prevent `EntityNotFoundException` when querying relationships containing soft-deleted references, optional/historical associations use Hibernate's `@NotFound(action = NotFoundAction.IGNORE)`:
     ```java
     @ManyToOne(fetch = FetchType.LAZY)
     @JoinColumn(name = "child_profile_id")
     @NotFound(action = NotFoundAction.IGNORE)
     private ChildProfile childProfile;
     ```
   - This treats soft-deleted relations as `null` or omits them from collections in-memory, supporting archival views without crashing entity hydration.

## Consequences

### Positive:
- **Financial & Audit Compliance:** Transaction history remains immutable in the database catalog.
- **Resilient Entity Hydration:** Aggregates and collections can be fetched without cascading `EntityNotFoundException` when legacy items are archived.

### Negative / Trade-offs:
- Hibernate forces `@ManyToOne` associations annotated with `@NotFound` to `FetchType.EAGER` to verify existence, requiring explicit indexing on foreign key columns.
