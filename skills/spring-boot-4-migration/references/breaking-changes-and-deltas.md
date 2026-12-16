# Spring Boot 4.0–4.2 Breaking Changes & Migration Reference

Detailed runtime pitfalls, modular starter mappings, and 4.1/4.2 deltas compiled from the official Spring Boot 4.0 Migration Guide, OpenLogic planning guide, and production post-mortems.

## 1. Silent Runtime & Test Breakages (Beyond Compile Errors)

These issues compile cleanly and surface only at startup, in tests, or in production:

- **Jackson 3 deserialization & ordering defaults:**
  - `FAIL_ON_NULL_FOR_PRIMITIVES` defaults to `true` in Jackson 3 (was `false`). JSON payloads with `null` for `int`/`long`/`boolean` fields fail with HTTP 400 unless changed to wrapper types (`Integer`, `Boolean`) or `@JsonSetter(nulls = Nulls.AS_EMPTY)`.
  - `SORT_PROPERTIES_ALPHABETICALLY` defaults to `true`; raw JSON string comparisons in tests may fail—use `jsonPath(...)` or `JSONAssert`.
  - If a third-party library pulls Jackson 2 (`com.fasterxml.jackson.databind`), custom Jackson 2 modules/serializers compile and are **silently ignored** by Spring MVC's Jackson 3 converter.
- **Lingering `javax.*` transitive dependencies:** Older SOAP/JAXB, validation, or servlet filter libraries pull `javax.*` alongside `jakarta.*`, causing `ClassNotFoundException` / `NoSuchMethodError` at startup. Audit `./gradlew dependencies` or `mvn dependency:tree` and exclude legacy artifacts.
- **Spring Security 7 strictness:**
  - Deprecated Security DSLs are removed; configure explicit `SecurityFilterChain` beans.
  - Legacy `AntPathRequestMatcher` is removed in favor of `PathPatternParser`; patterns with `**` in the middle of a path (e.g., `/api/**/public`) fail or stop matching.
  - Ensure `DispatcherType.ERROR` or `/error` handling matches your Security rules and include `spring-boot-starter-security-test` in test dependencies.
- **Validation exception shift:** Controller `@RequestParam`/`@PathVariable` constraints raise `HandlerMethodValidationException` (mapped by `ResponseEntityExceptionHandler` to `ProblemDetail`), whereas AOP `@Validated` on services/controllers raises `ConstraintViolationException`. Verify `@ControllerAdvice` handlers and integration tests match.
- **Undertow removal -> Tomcat/Jetty differences:** `spring-boot-starter-undertow` is removed (Servlet 6.1 baseline required). Switching to Tomcat changes URL solidus handling (`%2F`/`%5C`), multipart limits, and `server.forward-headers-strategy` proxy behavior.
- **Silent infrastructure dropouts & unbound properties:** Splitting `spring-boot-autoconfigure` means missing starters (or renamed `application.properties` keys) silently skip auto-configuration (e.g., H2 console 404, Flyway not running). Use `spring-boot-properties-migrator` temporarily to surface every renamed/removed key at startup.
- **`@SpringBootTest` & `@Nested` test shifts:** `@SpringBootTest` no longer auto-configures `TestRestTemplate` or `WebClient` implicitly (use `RestTestClient` with `@AutoConfigureRestTestClient`). `SpringExtension` context is test-method scoped by default; annotate with `@SpringExtensionConfig(useTestClassScopedExtensionContext = true)` if `@Nested` tests rely on class scope.
- **`@AutoConfigureMockMvc` HtmlUnit attributes:** Nested attribute syntax is required: `@AutoConfigureMockMvc(htmlUnit = @HtmlUnit(webClient = false, webDriver = false))`.

## 2. Spring Boot 4.1 & 4.2 Specific Deltas

When targeting **4.2.0** (beyond initial 4.0 changes):

- **4.1 Deltas:**
  - **Apache Derby retired & removed:** Migrate embedded Derby test/dev databases to H2 or HSQL.
  - **`layertools` jar mode removed:** Use modern container/buildpack tooling (`bootBuildImage`).
  - **Maven AOT test skipping:** `-DskipTests` no longer skips test AOT processing; use `-Dmaven.test.skip=true` when skipping test compilation/AOT.
  - **JPA bootstrap mode:** `deferred` requires an `AsyncTaskExecutor` bean or fails; `lazy` no longer sets a bootstrap executor implicitly.
  - **Tomcat tempdir cleanup:** Tomcat cleans up its temporary base directory on context close unless `server.tomcat.basedir` is set.
  - **jOOQ 3.20:** Requires Java 21 minimum.
- **4.2 Deltas (Spring Framework 7.1, Spring Security 7.2, Spring Data 2026.1):**
  - **`RestTemplate` officially deprecated:** `RestTemplate`, `RestTemplateBuilder`, `RestTemplateCustomizer`, and `TestRestTemplate` auto-configurations are deprecated; migrate toward `RestClient` and `RestTestClient`.
  - **Apache Pulsar deprecated:** `spring-boot-starter-pulsar` is deprecated.
  - **AMQP 1.0 support & defaults:** `spring-boot-starter-amqp` adds AMQP 1.0 support; verify RabbitMQ/AMQP transport and framing tests.
  - **Logback Janino removed from Boot BOM:** Conditional `<if>` blocks in `logback-spring.xml` no longer have managed Janino support.
  - **Proxy / forwarded headers:** Verify `X-Forwarded-Prefix` and redirect behavior behind reverse proxies.

## 3. Temporary Transitional Starters (Escape Hatches Only)

If an incremental migration is unavoidable:
- `spring-boot-starter-classic` / `spring-boot-starter-test-classic` temporarily restore Boot 3 starter granularity (they do **not** restore removed packages, Undertow, or `@MockBean`).
- `spring-boot-jackson2` provides temporary Jackson 2 bridge support while refactoring custom Jackson modules to `tools.jackson`.
- `spring-boot-properties-migrator` (`runtimeOnly`) logs deprecated/renamed properties at startup—remove before release and re-run verification.
