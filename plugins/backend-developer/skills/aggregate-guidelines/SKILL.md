---
name: aggregate-guidelines
description: DDD aggregate and JPA entity modelling guidelines. Load when working with files matching *Aggregate.java or *Entity.java patterns.
user-invocable: false
paths:
  - "**/*Aggregate.java"
  - "**/*Entity.java"
---

# Aggregate and Entity Guidelines

## Aggregate Structure
- An aggregate is a group of objects that change together as one consistency boundary; its root is the only entry point
- Load and save the whole aggregate through the root's repository; one transaction changes one aggregate
- Reference other aggregates by ID or business key, never by `@ManyToOne` / `@OneToMany`
- Child entities and value objects live inside the aggregate and are reached only through the root

## JPA Mapping
- `@Entity` on the root, with a protected no-args constructor for JPA (`@NoArgsConstructor(access = AccessLevel.PROTECTED)`)
- A `@Version` field for optimistic locking
- `@Id` for simple IDs; `@EmbeddedId` with an `@Embeddable` class for composite IDs (with `equals`, `hashCode` and `Serializable`)
- `@Enumerated(EnumType.STRING)` for enums, so reordering constants does not corrupt data
- Value objects as `@Embeddable` classes or records (Hibernate 6.2+). A nested structure that is always read with the root may be stored as JSON with `@JdbcTypeCode(SqlTypes.JSON)`
- Expose collections as unmodifiable views (`Collections.unmodifiableList`)

## Domain Logic
- Constructors or static factory methods validate the initial state: an aggregate is never created invalid
- No public setters; state changes go through domain methods (`activate()`, `rename(...)`, `update(data)`) that enforce the rules
- A method that would break a rule throws a domain exception (e.g., `PartnerArchivedException`)
- Keep the model behaviour-rich: services orchestrate, the aggregate decides

## Example
```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Partner {

    @Id
    private String id;

    @Version
    private Long version;

    private String name;

    @Enumerated(EnumType.STRING)
    private PartnerStatus status;

    @Embedded
    private ContactDetails contact;

    public Partner(String id, String name, ContactDetails contact) {
        this.id = Objects.requireNonNull(id);
        this.name = Objects.requireNonNull(name);
        this.contact = contact;
        this.status = PartnerStatus.ACTIVE;
    }

    public void update(String name, ContactDetails contact) {
        if (status == PartnerStatus.ARCHIVED) {
            throw new PartnerArchivedException(id);
        }
        this.name = Objects.requireNonNull(name);
        this.contact = contact;
    }

    public void archive() {
        status = PartnerStatus.ARCHIVED;
    }
}

@Embeddable
public record ContactDetails(String email, String phone) {
    public ContactDetails {
        if (email != null && !email.contains("@")) {
            throw new IllegalArgumentException("Invalid email: " + email);
        }
    }
}
```
