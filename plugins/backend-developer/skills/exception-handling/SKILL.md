---
name: exception-handling
description: Exception handling guidelines for Spring Boot services covering domain exceptions, @RestControllerAdvice and ProblemDetail responses. Load when working with files matching *Exception.java, *ExceptionHandler.java or *ControllerAdvice.java.
user-invocable: false
paths:
  - "**/*Exception.java"
  - "**/*ExceptionHandler.java"
  - "**/*ControllerAdvice.java"
---

# Exception Handling Guidelines

## Domain Exceptions
- One exception per business problem, extending `RuntimeException`, named `[Entity][Problem]Exception` (e.g., `PartnerNotFoundException`)
- Carry the context as final fields with `@Getter` (IDs, attributes) and use a fixed message constant
- Add `@Serial private static final long serialVersionUID`
- Give each exception a stable error type that clients can rely on (a constant or a URI)

## Mapping to HTTP
- Map exceptions in one `@RestControllerAdvice`, not in controllers
- Status codes: `404` not found, `409` conflict or duplicate, `400` (or `422`) business rule violation, `403` not allowed
- Answer with `ProblemDetail` (RFC 9457, Spring 6+): `type`, `title`, `status`, `detail`, plus extra properties where useful
- Extend `ResponseEntityExceptionHandler`, so Spring MVC's own errors (validation, unreadable JSON, unsupported method) also come back as `ProblemDetail`
- Unexpected exceptions: `500` with a generic message, logged once with the stack trace. Never return a stack trace to the client
- Include a correlation or trace id so a client's report can be matched with the logs

## Example
```java
@Getter
public class PartnerNotFoundException extends RuntimeException {

    @Serial
    private static final long serialVersionUID = 1L;

    public static final URI TYPE = URI.create("/problems/partner-not-found");
    private static final String MESSAGE = "Partner does not exist";

    private final String partnerId;

    public PartnerNotFoundException(String partnerId) {
        super(MESSAGE);
        this.partnerId = partnerId;
    }
}

@RestControllerAdvice
public class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(PartnerNotFoundException.class)
    public ProblemDetail handle(PartnerNotFoundException ex) {
        var problem = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        problem.setType(PartnerNotFoundException.TYPE);
        problem.setProperty("partnerId", ex.getPartnerId());
        return problem;
    }

    @ExceptionHandler(PartnerAlreadyExistsException.class)
    public ProblemDetail handle(PartnerAlreadyExistsException ex) {
        var problem = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
        problem.setType(PartnerAlreadyExistsException.TYPE);
        return problem;
    }
}
```
