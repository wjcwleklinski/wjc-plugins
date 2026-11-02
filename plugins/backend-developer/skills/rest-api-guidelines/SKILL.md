---
name: rest-api-guidelines
description: REST API and Spring MVC controller guidelines covering thin controllers, status codes, ETags, paging, sorting and filtering. Load when working with files matching *Controller.java or *Api.java.
user-invocable: false
paths:
  - "**/*Controller.java"
  - "**/*Api.java"
---

# REST API and Controller Guidelines

## Controllers
- Keep controllers thin: map HTTP to a service call and the result back to HTTP; no business rules
- API-first projects: implement the interface generated from the OpenAPI spec. Change the spec, never the generated code (`target/generated-sources`, `build/generated`)
- Constructor injection; return `ResponseEntity<T>` from every endpoint method
- `@Valid` on request bodies; `@Validated` on the class when path or query parameters carry constraints

## Status Codes and Headers
- `201 Created` with a `Location` header for a created resource (`ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}")`)
- `204 No Content` for a successful update or delete without a body
- `404`, `409`, `400` and `403` come from exception handling (see exception-handling), not from `if`s in the controller
- Return an `ETag` built from the entity's `@Version` on GET; check `If-Match` on updates and answer `412 Precondition Failed` when it is stale

## Lists
- Page with `Pageable` and return the page metadata (total, page, size)
- Sort only by an allow-list of API sort keys mapped to entity paths. Never pass a client's sort field straight to JPA: it exposes the model and fails on unknown paths
- Filter in the database with a `Specification` built from the search criteria

## Example
```java
@RestController
@RequestMapping("/partners")
@RequiredArgsConstructor
public class PartnerController {

    private final PartnerService partnerService;

    @PostMapping
    public ResponseEntity<Void> createPartner(@Valid @RequestBody CreatePartnerRequest request) {
        var id = partnerService.createPartner(request);
        var location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(id)
                .toUri();
        return ResponseEntity.created(location).build();
    }

    @GetMapping("/{id}")
    public ResponseEntity<PartnerResponse> getPartner(@PathVariable String id) {
        var partner = partnerService.getPartner(id);
        return ResponseEntity.ok()
                .eTag("\"" + partner.version() + "\"")
                .body(partner);
    }

    @GetMapping
    public ResponseEntity<PartnerPageResponse> getPartners(@Valid PartnerSearchCriteria criteria, Pageable pageable) {
        return ResponseEntity.ok(partnerService.findPartners(criteria, pageable));
    }
}
```
