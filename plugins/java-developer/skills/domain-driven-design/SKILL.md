---
name: domain-driven-design
description: Tactical domain-driven design for Java - aggregates and their invariants, entities, value objects, domain events, repositories, domain services, bounded contexts, and persisting the model with JPA. Use when creating or changing domain classes, adding a business rule, or deciding where a rule or a piece of state belongs.
---

# Domain-Driven Design (tactical)

Where the codebase already models its domain differently, follow it and stay consistent. Point out
a deviation instead of refactoring it unasked.

## Language

- Name classes, methods and fields with the words the business uses: `order.confirm()`, not
  `orderService.updateStatus(order, CONFIRMED)`. If a term is unclear, ask instead of inventing one.
- A word means one thing inside a bounded context. The same word in two contexts can be two models
  (`Customer` in billing and in shipping); don't merge them into one class to reuse it.

## Aggregates

- An aggregate is the group of objects that must be consistent at the end of every transaction. Its
  root is the only way in, and it enforces every rule that spans its parts.
- Keep aggregates small: include only what must be consistent immediately. Everything else is
  referenced by ID and updated through domain events (eventually consistent).
- Reference another aggregate by a typed ID (`CustomerId`), never by an object reference or a JPA
  association.
- One transaction changes one aggregate. A use case that must change two changes the first and
  reacts to its event to change the second; if that is not acceptable, the boundary is wrong.
- Always valid: constructors and factories reject invalid state. Every command method checks its
  rules first, then either leaves the aggregate valid or throws without changing anything.
- No public setters and no public no-args constructor. State changes through methods named after
  the business action (`changeQuantity(lineId, quantity)`, `cancel(reason)`).
- Never hand out internal mutable state: return `List.copyOf(lines)`, and change children only
  through the root.
- Optimistic locking on the root (a `@Version` field). A change to a child must also bump the
  root's version, or two users can each change a different child and together break a rule that
  spans both. With Spring Data JPA, load the root with
  `@Lock(LockModeType.OPTIMISTIC_FORCE_INCREMENT)` for such use cases.

## Entities and value objects

- Entity: has an identity and a lifecycle. `equals` and `hashCode` use the ID only. Create the ID in
  the domain (`OrderId.newId()` from a UUID), so the object is complete before it is saved.
- Value object: defined by its values, immutable, validates itself. Use a `record` with a compact
  constructor; operations return a new instance (`price.add(tax)`).
- Replace a primitive with a value object when it carries a rule or is easy to mix up: IDs, money,
  email, quantity, percentage, date range. `assign(OrderId, CustomerId)` cannot be called with the
  arguments swapped; `assign(UUID, UUID)` can. Not every `String` needs its own type.
- Money is `BigDecimal` plus `Currency`, never `double`.

## Behaviour

- Put a rule on the object whose data it reads. A service doing
  `if (order.getStatus() == DRAFT && !order.getLines().isEmpty())` is an anemic model: move the
  rule into `Order`.
- Domain service: only for a rule that belongs to no single aggregate (a price computed from a
  product and the customer's contract). Stateless, named after the domain operation, takes and
  returns domain objects. It does not load or save; the application service does.
- Domain exceptions name the broken rule (`OrderAlreadyShippedException`) and carry the IDs. No HTTP
  status codes or framework types in the domain.
- Pass time in (`Instant now` or a `Clock`) instead of calling `Instant.now()` inside domain
  methods, so time-dependent rules can be tested.

## Domain events

- A record named in the past tense, holding what happened:
  `OrderConfirmed(OrderId orderId, Money total, Instant occurredAt)`.
- The aggregate records its events; the application service publishes them after saving
  (`pullEvents()` on the root, or Spring Data's `AbstractAggregateRoot` when the domain may depend
  on Spring).
- Side effects outside the transaction run after the commit: `@TransactionalEventListener(phase =
  AFTER_COMMIT)` in the same process, a transactional outbox for messages to other services.
- Messages for other services are a separate, versioned contract. Map domain events to them; never
  publish domain classes.

## Repositories

- One repository per aggregate root, never per child. Its interface belongs to the domain (or the
  application's outbound ports) and speaks its language: `Optional<Order> findById(OrderId)`,
  `void save(Order)`, `List<Order> findAwaitingPayment(Instant placedBefore)`.
- It loads and saves whole aggregates. Screens and lists that only read use a separate query that
  returns read models (records projected by the database), not aggregates.
- No persistence types in its signature: no JPA entities, `Specification` or `EntityManager`.

## Persisting with JPA

Pick one style per bounded context and keep to it:

1. **Plain domain, mapped in the adapter.** The domain has no JPA annotations; the persistence
   adapter has its own JPA entities and maps both ways. It rebuilds an aggregate through a dedicated
   factory (`Order.restore(...)`) that sets state without raising events or re-running
   creation-only rules. More code, fully independent model. The default for new hexagonal code.
2. **Annotated domain.** JPA annotations on the aggregate classes. Less code, with constraints:
   protected no-args constructor, field access, non-final fields, `@Embeddable` value objects
   (records work from Hibernate 6.2), `@Enumerated(EnumType.STRING)`, children mapped with
   `cascade = ALL, orphanRemoval = true` inside the aggregate only, and no association to another
   aggregate.

## Bounded contexts

- Each context has its own model and package (or module). Contexts talk through IDs, published
  events or an explicit API; one never imports another's domain classes.
- Translate a foreign or legacy model at the boundary (an anti-corruption layer in the adapter), so
  its names and quirks don't leak into your model.

## Example

```java
public record OrderId(UUID value) {
    public OrderId {
        Objects.requireNonNull(value, "value");
    }

    public static OrderId newId() {
        return new OrderId(UUID.randomUUID());
    }
}

public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount, "amount");
        Objects.requireNonNull(currency, "currency");
        // One scale per currency, so 10.0 and 10.00 are equal (record equals uses BigDecimal.equals).
        amount = amount.setScale(currency.getDefaultFractionDigits(), RoundingMode.UNNECESSARY);
    }

    public static Money zero(Currency currency) {
        return new Money(BigDecimal.ZERO, currency);
    }

    public Money add(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("Cannot add " + other.currency + " to " + currency);
        }
        return new Money(amount.add(other.amount), currency);
    }

    public Money times(int factor) {
        return new Money(amount.multiply(BigDecimal.valueOf(factor)), currency);
    }
}

public record OrderLine(ProductId productId, int quantity, Money unitPrice) {
    public OrderLine {
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive: " + quantity);
        }
    }

    Money subtotal() {
        return unitPrice.times(quantity);
    }
}

public class Order {

    private final OrderId id;
    private final CustomerId customerId; // another aggregate: referenced by ID
    private final Currency currency;
    private final List<OrderLine> lines = new ArrayList<>();
    private final List<DomainEvent> events = new ArrayList<>();
    private OrderStatus status = OrderStatus.DRAFT;

    public Order(OrderId id, CustomerId customerId, Currency currency) {
        this.id = Objects.requireNonNull(id);
        this.customerId = Objects.requireNonNull(customerId);
        this.currency = Objects.requireNonNull(currency);
    }

    public void addLine(ProductId productId, int quantity, Money unitPrice) {
        requireDraft();
        if (!unitPrice.currency().equals(currency)) {
            throw new CurrencyMismatchException(id, currency, unitPrice.currency());
        }
        lines.add(new OrderLine(productId, quantity, unitPrice));
    }

    public void confirm(Instant now) {
        requireDraft();
        if (lines.isEmpty()) {
            throw new EmptyOrderException(id);
        }
        status = OrderStatus.CONFIRMED;
        events.add(new OrderConfirmed(id, total(), now));
    }

    public Money total() {
        return lines.stream().map(OrderLine::subtotal).reduce(Money.zero(currency), Money::add);
    }

    public List<OrderLine> lines() {
        return List.copyOf(lines);
    }

    public List<DomainEvent> pullEvents() {
        var pulled = List.copyOf(events);
        events.clear();
        return pulled;
    }

    private void requireDraft() {
        if (status != OrderStatus.DRAFT) {
            throw new OrderNotDraftException(id, status);
        }
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Order other && id.equals(other.id);
    }

    @Override
    public int hashCode() {
        return id.hashCode();
    }
}
```
