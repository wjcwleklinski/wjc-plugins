---
name: java-security-review
description: Security review of Java and Spring Boot code - maps the attack surface, traces untrusted input to dangerous sinks (SQL and JPQL, deserialization, XML, SpEL and EL, files, commands, outgoing URLs), and checks authentication, authorization and object ownership, Spring Security and Actuator configuration, secrets, cryptography and data exposure. Reports only exploitable findings, each with its attack path. Use when the user asks for a security review of a change, branch, module or whole service.
argument-hint: "[uncommitted | branch | <commit or range> | <paths> | service]"
context: fork
---

# Java security review

Report only what an attacker can actually exploit, each with the path from where the attacker's
input enters to where it does harm. You report only: don't edit files, send requests to running
systems, or post anything anywhere. Never print the value of a secret; name its file and line.

Request: $ARGUMENTS

## 1. Scope

- A change: `uncommitted` (`git diff HEAD` plus untracked files), `branch`
  (`git diff $(git merge-base <base> HEAD) HEAD`, `<base>` from
  `git symbolic-ref --short refs/remotes/origin/HEAD`, else `main`, else `master`), a commit or a
  range. Nothing named: the uncommitted changes if there are any, otherwise the branch.
- `service` or a path: the whole codebase or that module. Go deep where a mistake costs the most
  (authentication, money, personal data, file handling, anything reachable without login) and say
  what you did not read.
- For a change, also read the code it reaches: an innocent change can make an existing sink
  reachable or remove a check that protected it.
- Read the README, CLAUDE.md or AGENTS.md first: they may say what sits in front of the service
  (gateway, authentication proxy) and what is trusted.

## 2. Map the attack surface

- **Entry points:** controller methods, filters and interceptors, message listeners
  (`@KafkaListener`, `@RabbitListener`, `@JmsListener`, `@SqsListener`), webhooks, file imports,
  scheduled jobs that read external data, GraphQL resolvers.
- **Who can call them:** the `SecurityFilterChain` (`permitAll`, matcher order, `anyRequest()`,
  `web.ignoring()`), method security (`@EnableMethodSecurity`, `@PreAuthorize`, `@Secured`), and
  what the docs say about the gateway.
- **Untrusted data:** path variables, query parameters, bodies, headers (including `Host` and
  `X-Forwarded-*`), cookies, uploaded files, messages from other systems, and data users stored
  earlier.

## 3. Sinks and checks

**Injection**
- SQL, JPQL, HQL: input concatenated or formatted into `createQuery`, `createNativeQuery`,
  `@Query`, `JdbcTemplate` or `Statement`. Column names and `ORDER BY` from input cannot be bound
  as parameters: they need an allow-list. `root.get(userField)` in Criteria or Specifications and
  `Sort.by(userInput)` need one too.
- OS commands: `Runtime.exec` or `ProcessBuilder` with input, especially through `sh -c`.
- SpEL: `parseExpression(input)`, or a `StandardEvaluationContext` evaluating anything
  user-influenced (use `SimpleEvaluationContext`).
- Bean Validation: a custom `ConstraintValidator` passing input into
  `buildConstraintViolationWithTemplate` is EL injection, which can mean remote code execution.
- Server-side templates: a view name or template fragment built from input (Thymeleaf
  preprocessing `__${...}__`, FreeMarker or Velocity templates from users).
- LDAP filters and XPath built from input.

**Deserialization and parsing**
- `ObjectInputStream.readObject`, XStream or Kryo on untrusted data without a strict allow-list.
- Jackson polymorphic typing on untrusted input: `activateDefaultTyping`, `enableDefaultTyping`,
  `@JsonTypeInfo(use = Id.CLASS)`; Spring Kafka `JsonDeserializer` with trusted packages `*` and
  type headers.
- SnakeYAML `new Yaml().load(...)` before 2.0 on untrusted input.
- XML parsers (`DocumentBuilderFactory`, `SAXParserFactory`, `XMLInputFactory`,
  `TransformerFactory`, `SchemaFactory`, JAXB) without DTDs and external entities disabled (XXE).
- Archive extraction that doesn't check entry paths (zip slip) or sizes (zip bombs).

**Files and URLs**
- Path traversal: `Path.of(base, input)`, `base.resolve(input)` or `new File(dir, input)` without
  `normalize()` and a `startsWith(base)` check; `getOriginalFilename()` used as a path.
- Uploads: no size limit, type trusted from the extension or `Content-Type`, stored where it can be
  served or executed, served back with a user-controlled content type.
- SSRF: `RestTemplate`, `RestClient`, `WebClient`, `HttpClient` or `URL.openStream` with a
  user-controlled URL or host, reaching internal services or cloud metadata (`169.254.169.254`).
  Needs a host allow-list and no blind redirect following.
- Open redirect: `"redirect:" + input` or a `Location` header from input.

**Authentication and authorization**
- An endpoint reachable without login that should not be: a too-broad `permitAll()`, a broad
  matcher before a specific one, no `anyRequest().authenticated()`.
- A sensitive action without an authorization check, `@PreAuthorize` without method security
  enabled, or `@PreAuthorize` on a method only called from the same class (the proxy is bypassed).
- IDOR: an object loaded by an ID from the request (`findById(id)`) without checking it belongs to
  the caller or the caller's tenant; a tenant or user ID taken from the body instead of the token.
- Mass assignment: a request bound straight to an entity (`@RequestBody Order`, `@ModelAttribute`),
  so the client can set `id`, `status`, `ownerId` or `role`.
- Tokens: hand-written JWT parsing, signature not verified, `alg: none` accepted, issuer or audience
  not checked, an ID token accepted as an access token, a short or hardcoded HMAC secret.
- CSRF disabled while authentication rides on cookies (sessions, or a JWT in a cookie). It is fine
  for bearer-token APIs.
- CORS: `allowedOrigins("*")` or `allowedOriginPatterns("*")` together with `allowCredentials(true)`,
  or the request's `Origin` reflected.
- Passwords not stored with a `PasswordEncoder` (bcrypt, Argon2, PBKDF2); `NoOpPasswordEncoder`, MD5
  or SHA hashes.

**Configuration and exposure**
- Actuator: `management.endpoints.web.exposure.include=*`, or `env`, `heapdump`, `configprops`,
  `loggers`, `threaddump`, `shutdown` reachable without authentication on the public port.
- H2 console, Swagger UI or dev profiles enabled in production configuration;
  `server.error.include-stacktrace` or `include-message` set to `always`.
- Secrets in code, `application*.yml`, Dockerfiles, committed `.env` files, or as property defaults
  (`${DB_PASSWORD:secret}`).
- TLS turned off: a `TrustManager` that trusts everything, a `HostnameVerifier` returning `true`,
  `http://` for calls that carry credentials or personal data.

**Cryptography and randomness**
- `java.util.Random` or `Math.random()` for tokens, reset codes or IDs that must be unguessable
  (`SecureRandom`; `UUID.randomUUID()` is fine).
- `Cipher.getInstance("AES")` (that is ECB), a static or zero IV, a reused GCM nonce, MD5 or SHA-1
  for signatures or integrity, hardcoded keys.
- Tokens or MACs compared with `equals` instead of `MessageDigest.isEqual`.

**Data exposure**
- Responses that return entities or internal fields: password hashes, other users' data, internal
  flags.
- Secrets or personal data in logs, exception messages or metric tags, including `toString()` of
  records and Lombok `@Data` or `@ToString` classes.
- Error responses that reveal stack traces, SQL or class names.

**Dependencies**
- Report a vulnerable library only when the build pins a version you know is affected and the code
  uses the affected feature. Don't guess CVEs.

## 4. Check every finding before you report it

- Trace source → transformations and checks → sink. Confirm the source is attacker-controlled and
  that nothing on the path neutralises it: bound parameters, an allow-list, a Spring Security rule,
  a `@Pattern` constraint, the gateway.
- Write the attack: the request or message the attacker sends, and what they get.
- Confidence **High** when the whole path is in the code; **Medium** when it depends on
  configuration or deployment you could not see (name it). Drop anything lower.
- Don't report, unless the user asked for hardening advice: missing rate limiting or other denial
  of service, missing security headers on a JSON API, generic "validate input" advice, test code,
  outdated libraries without a known applicable CVE, attacks that need an already-compromised
  server or admin account, log injection with nothing that interprets the logs.

## 5. Report

```
## Security review: <scope>
Attack surface: <entry points in scope and who can reach them>
<Overall risk in one or two sentences.>

1. **<Title>** (Critical | High | Medium, confidence High | Medium)
   - Where: `path/to/Sink.java:42`, reached from `POST /orders/{id}/notes` (`OrderController.java:31`)
   - Attack: <what the attacker sends → what happens>
   - Fix: <concrete change; a short snippet if it helps>
   - CWE: <number>

Not checked: <configuration outside the repository, gateway rules, runtime settings, other services>
```

- **Critical:** unauthenticated remote code execution, authentication bypass, SQL injection, mass
  data exposure.
- **High:** injection or code execution after login, IDOR on sensitive data, privilege escalation,
  SSRF into the internal network, secrets in the repository.
- **Medium:** needs unusual conditions or has limited impact: open redirect, CSRF on a low-value
  action, internal details in error responses.

Number findings, most severe first, so the user can say "fix 1 and 3". Nothing found:
`No exploitable issues found.` and one line on what you covered.
