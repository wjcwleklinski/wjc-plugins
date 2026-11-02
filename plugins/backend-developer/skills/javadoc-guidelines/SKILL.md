---
name: javadoc-guidelines
description: Javadoc writing guidelines. Helps write focused, business-relevant Javadocs for Java classes, methods, and packages. Invoke with /javadoc-guidelines or let Claude load it when javadoc generation is requested.
---

# Javadoc Writing Guidelines

## General Principles
- **Ask user for scope** -- ticket, package, class, method, field -- if not specified, ask explicitly
- If the user names a task, use the requirements they give for context
- **Write javadocs only for non-obvious elements** -- Skip simple getters, setters, or DTOs
- **Focus on behavior, not implementation** -- Describe what, not how
- **Be concise but informative**
- **Use the project's domain language**
- **Include {@link} references** for cross-referencing
- **Follow the Javadoc style already in the codebase**

## Package-Level Documentation
Place comprehensive documentation in `package-info.java` files **only for top-level packages** that represent complex domains. Avoid creating package-info.java for inner/sub-packages.

```java
/**
 * <h1>Date and time handling</h1>
 * <p>All dates and times are stored in UTC and exchanged in RFC 3339 format.</p>
 * <ul>
 *     <li>datetime - {@link java.time.LocalDateTime}</li>
 *     <li>date - {@link java.time.LocalDate}</li>
 *     <li>timestamp - {@link java.time.Instant}</li>
 * </ul>
 **/
package com.example.shop.serde;
```

## Class-Level Documentation
Document classes representing domain concepts, complex algorithms, or non-obvious functionality.

```java
/**
 * A customer's order from checkout until delivery or cancellation.
 * <ol>
 *     <li>Lines can change only while the order is {@link OrderStatus#OPEN}</li>
 *     <li>After {@link #confirm()} the order is fixed; only {@link #cancel(String)} is allowed</li>
 *     <li>A cancelled order is never reopened</li>
 * </ol>
 */
public class Order {
```

**DON'T** write trivial javadocs:
```java
// BAD
/** Repository for orders */
public interface OrderRepository extends JpaRepository<Order, UUID> {
```

## Method-Level Documentation
Document complex methods, business rules, or non-obvious behavior.

```java
/**
 * Returns the orders a customer may still cancel: confirmed, not shipped, and placed within the
 * cancellation window.
 * @param customerId customer whose orders are returned
 * @param pageable page and sort of the result
 * @return page of cancellable orders, empty if the customer has none
 */
public Page<OrderSummary> getCancellableOrders(String customerId, Pageable pageable) {
```

**DON'T** document obvious parameters:
```java
// BAD
/** Gets the ID @return the ID */
public abstract I getId();
```

## Field-Level Documentation
Use javadoc for fields only when their purpose is not obvious from the name or type.

```java
/** Time (seconds) the response can be cached by browsers */
private int maxAge;
```

## What NOT to Document
- Simple DTOs and records without business logic
- Obvious getters, setters, and builder methods
- Standard Spring Boot controllers without complex logic
- Simple repository interfaces extending JpaRepository
- Private utility methods with self-explanatory names
- Test classes (unless testing complex scenarios)

## Focus Javadoc Efforts On
1. **Domain complexity** -- aggregates, business rules, complex algorithms
2. **Integration patterns** -- message listeners, clients of other services
3. **Configuration** -- complex configuration classes
4. **Non-obvious behavior** -- methods that do more than their name suggests
5. **Why over how** -- explain reasoning behind decisions
