---
name: jpa-repository-specification
description: Spring Data JPA repository and Specification guidelines for database access and dynamic filtering. Load when working with files matching *Repository.java or *Specification.java.
user-invocable: false
paths:
  - "**/*Repository.java"
  - "**/*Specification.java"
---

# JPA Repository & Specification Guidelines

## Repository Interfaces
- Define repositories as interfaces extending `JpaRepository<Entity, IdType>`
- Also extend `JpaSpecificationExecutor<Entity>` when the entity needs dynamic search
- One repository per aggregate root, not per child entity

```java
public interface PartnerRepository extends JpaRepository<Partner, String>, JpaSpecificationExecutor<Partner> {
}
```

## Query Methods
- Use derived query names for simple queries (`findByStatus`)
- For complex queries, use `@Query` with JPQL or native SQL
- Prefer JPQL for entity queries; use native SQL for database-specific features such as PostgreSQL JSONB
- Add `@Modifying` to update and delete queries; they bypass `@Version` and the persistence context, so clear it where entities are reused

**JPQL Example:**
```java
@Query("select p from Partner p where p.status = :status and p.createdAt < :before")
List<Partner> findStaleByStatus(PartnerStatus status, Instant before);
```

**Native SQL Example (JSONB):**
```java
@Query(value = """
    SELECT * FROM product
    WHERE attributes ->> 'parentId' = :parentId
    """, nativeQuery = true)
List<Product> findAllByParentId(String parentId);
```

## Specification Pattern
- Use a `Specification` for dynamic, composable filtering
- A record holding a `SearchCriteria` record works well
- Build a predicate only for criteria that are set (`Optional` + streams), and combine them with `and`
- Text search: `like` on a lower-cased column, with `%` and `_` in the user's input escaped

```java
public record StoreSpecification(SearchCriteria criteria) implements Specification<Store> {

    @Override
    public Predicate toPredicate(Root<Store> root, CriteriaQuery<?> query, CriteriaBuilder cb) {
        return Stream.of(
                Optional.ofNullable(criteria.partnerId()).map(id -> cb.equal(root.get("partnerId"), id)),
                Optional.ofNullable(criteria.status()).map(status -> cb.equal(root.get("status"), status)),
                Optional.ofNullable(criteria.ids()).filter(ids -> !ids.isEmpty()).map(ids -> root.get("id").in(ids)),
                Optional.ofNullable(criteria.search()).filter(s -> !s.isBlank())
                        .map(s -> cb.like(cb.lower(root.get("name")), "%" + escapeLike(s.toLowerCase(Locale.ROOT)) + "%", '\\')))
            .flatMap(Optional::stream)
            .reduce(cb::and)
            .orElse(cb.conjunction());
    }

    private static String escapeLike(String s) {
        return s.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_");
    }

    @Builder
    public record SearchCriteria(String partnerId, StoreStatus status, List<String> ids, String search) {
    }
}
```

## Best Practices
- **Delegate filtering and aggregation to the database** using queries and specifications
- **Never expose JPA entities in API responses**: always map to DTOs
- **Use projections** for multi-join or partial reads
- **Paginate** every query that may return many rows
- **Document** complex queries and specifications
