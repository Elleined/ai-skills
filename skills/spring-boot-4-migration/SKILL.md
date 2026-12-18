---
name: spring-boot-4-migration
description: Use when upgrading or migrating a Java Spring Boot 3.x/3.5 application to Spring Boot 4.0, 4.1, or 4.2, configuring NullAway JSpecifyMode for Spring Framework 7, or fixing broken modular starters, Jackson 3 imports, and test slices after a Boot 4 bump.
---

# Spring Boot 3.5 to 4.2 Migration

Upgrade Spring Boot 3.5 applications to Spring Boot 4.2 systematically: write unit tests before migrating, eliminate 3.5 deprecations, adopt modular starters and Jackson 3, enable NullAway JSpecify mode, prove the migration with passing `test` and `build` runs, and remove the one-time setup/migration skills once verified.

**Violating the letter of the verification rules is violating the spirit of the rules.** Never report a migration done from compilation alone or defer testing to CI.

## Authoritative References

- [Spring Boot 4.0 Migration Guide (Official Wiki)](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
- [Planning a Spring Boot 4 Migration (OpenLogic)](https://www.openlogic.com/blog/planning-spring-boot-4-migration)
- [Spring Boot 3.x -> 4.0 Migration: What Actually Broke (Eddy Benchek)](https://dev.to/eddybenchek/spring-boot-3x-40-migration-what-actually-broke-and-how-we-fixed-it-36ap)

## Migration Workflow

Follow this order to avoid debugging layered failures simultaneously:

1. **Write unit tests first (before migrating):** Before bumping Spring Boot, write unit tests covering core business logic, controllers, validation, and serialization behavior on the `3.5.x` baseline, and run the test suite to establish a passing safety net.
2. **Prep on 3.5.x:** Upgrade to the latest Spring Boot `3.5.x` patch on a dedicated branch, fix all compiler deprecation warnings (deprecated APIs in 3.x are removed in 4.0), and check third-party compatibility (Servlet 6.1, Jakarta EE 11, Springdoc 3.x, Testcontainers 2.x).
3. **Audit transitive `javax.*` & baseline:** Require Java 17+ (21/25 recommended) and Gradle `8.14+` / `9.x` (or Maven 3.9+). Inspect dependencies (`./gradlew dependencies` or `mvn dependency:tree`) for lingering `javax.*` artifacts and exclude/upgrade them.
4. **Update build, modular starters, and NullAway:** Bump `org.springframework.boot` to `4.2.0`, replace monolithic starters with modular `4.x` starters and `*-test` starters, and add `option("NullAway:JSpecifyMode", "true")` (see NullAway section below).
5. **Update code & test slices:** Move `@WebMvcTest`/`@AutoConfigureMockMvc` packages, switch `com.fasterxml.jackson.databind.*` to `tools.jackson.databind.*`, replace `@MockBean`/`@SpyBean` with `@MockitoBean`/`@MockitoSpyBean`, and update Spring Security 7 DSL/path patterns.
6. **Audit properties with migrator:** Temporarily add `spring-boot-properties-migrator` at `runtimeOnly` / `runtime`, run tests/startup to catch renamed or removed `application.properties`/`yml` keys, update them, then **remove** the migrator dependency.
7. **Rerun unit tests & build, and fix errors:** Run the full test and build commands locally (`./gradlew build` / `.\gradlew.bat build` / `./mvnw verify`) after your final code/config edit. If any test, NullAway, or build error occurs, fix it and rerun until exit code `0`.
8. **Remove one-time skills after verification passes:** Only **after** the unit tests and build command pass cleanly, remove the one-time setup and migration skills from the target repository (`improving-project-setup`, `standardizing-spring-boot-repo`, and `spring-boot-4-migration`).

## Quick Reference: 3.5 to 4.2 Replacements

| Area | Spring Boot 3.5 | Spring Boot 4.2 |
|---|---|---|
| Web starter | `spring-boot-starter-web` | `spring-boot-starter-webmvc` |
| HTTP client starter | Bundled in `starter-web` | `spring-boot-starter-restclient` |
| Test starters | `spring-boot-starter-test` alone | Add modular `*-test` starters (`spring-boot-starter-webmvc-test`, `spring-boot-starter-validation-test`, `spring-boot-starter-mail-test`, `spring-boot-starter-actuator-test`, `spring-boot-starter-data-jpa-test`) |
| `@WebMvcTest` | `org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest` | `org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest` |
| `@AutoConfigureMockMvc` | `org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc` | `org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc` |
| Mock beans | `@MockBean` / `@SpyBean` (removed) | `@MockitoBean` / `@MockitoSpyBean` (`org.springframework.test.context.bean.override.mockito`) |
| Jackson databind | `com.fasterxml.jackson.databind.ObjectMapper` | `tools.jackson.databind.ObjectMapper` / `JsonMapper` (`com.fasterxml.jackson.annotation.*` stays unchanged) |
| Jackson customizer | `Jackson2ObjectMapperBuilderCustomizer` | `org.springframework.boot.jackson.autoconfigure.JsonMapperBuilderCustomizer` |
| HTTP client & test | `RestTemplate` (deprecated in 4.2), `TestRestTemplate` | `RestClient`, `RestTestClient` (`@AutoConfigureRestTestClient`) |
| Embedded Undertow | `spring-boot-starter-undertow` (removed) | `spring-boot-starter-tomcat` (default) or `spring-boot-starter-jetty` |
| Springdoc OpenAPI | `springdoc-openapi-starter-webmvc-ui:2.x` | `springdoc-openapi-starter-webmvc-ui:3.x` (e.g., `3.3.0`) |

For full 4.0–4.2 deltas (Derby removal, `layertools` removal, AMQP 1.0, Janino logging, Tomcat cleanup, Jackson 3 defaults, Security 7, and temporary `-classic` / `jackson2` bridges), read [references/breaking-changes-and-deltas.md](references/breaking-changes-and-deltas.md).

## NullAway and JSpecify Configuration

Spring Framework 7 and Spring Boot 4 annotate public APIs with JSpecify (`@NullMarked`, `@Nullable`). Always add `option("NullAway:JSpecifyMode", "true")` to your Error Prone configuration so NullAway enforces JSpecify type-use semantics on generics, arrays, and Spring return types.

```groovy
import net.ltgt.gradle.errorprone.CheckSeverity

dependencies {
    implementation 'org.jspecify:jspecify:1.0.1'
    errorprone 'com.google.errorprone:error_prone_core:2.53.0'
    errorprone 'com.uber.nullaway:nullaway:0.14.4'
}

tasks.withType(JavaCompile).configureEach {
    options.errorprone {
        check("NullAway", CheckSeverity.ERROR)
        option("NullAway:AnnotatedPackages", "com.example")
        option("NullAway:JSpecifyMode", "true")
    }
    if (name.toLowerCase().contains("test")) {
        options.errorprone {
            disable("NullAway")
        }
    }
}
```

- **JDK 21 toolchain note:** If building on Java 21 (instead of Java 25+), add `options.compilerArgs.add("-XDaddTypeAnnotationsToSymbol=true")` so `javac` preserves type-use annotations in symbols for NullAway.
- **Expect new main-source fixes:** Spring methods like `MultipartFile.getOriginalFilename()`, `ObjectError.getDefaultMessage()`, `ResponseEntity.getBody()`, and `RestClient.ResponseSpec.body(...)` are `@Nullable` under JSpecify; handle nulls explicitly (null check, `Objects.requireNonNullElse`, or `@Nullable` from `org.jspecify.annotations`).

## Mandatory Post-Migration Verification

After migrating—and after every cleanup edit such as removing `spring-boot-properties-migrator`—**ALWAYS run both test and build verification commands**, fix any errors, and re-run until exit code `0`:

```bash
# Gradle (Linux / macOS)
./gradlew test
./gradlew build
```

```powershell
# Gradle (Windows)
.\gradlew.bat test
.\gradlew.bat build
```

```bash
# Maven
./mvnw test
./mvnw verify
```

Do not claim migration success until all unit tests, integration tests, Error Prone/NullAway checks, and artifact packaging pass locally.

## Post-Verification Skill Cleanup

Once the unit tests and build command have passed with exit code `0`, remove these one-time setup and migration skills from the target repository (if installed in `.agents/skills/` / `skills-lock.json`):

- `improving-project-setup`
- `standardizing-spring-boot-repo`
- `spring-boot-4-migration`

```bash
npx skills remove improving-project-setup standardizing-spring-boot-repo spring-boot-4-migration -y
```

*(If `skills-lock.json` or `.agents/skills/` still contains any of those directories when `npx skills remove` is unavailable, remove those skill folders and their `skills-lock.json` entries manually.)*

## Red Flags — STOP and Fix Before Reporting Done

| Excuse | Reality |
|---|---|
| "We'll write unit tests after migrating to Boot 4" | Write unit tests **before** migrating so you have a 3.5 baseline to detect Jackson 3, Security 7, and NullAway regressions. |
| "Compilation passed, CI will run tests" | Jackson 3 defaults, Security 7 rules, and modular test slices break at runtime/test time. Run `test` and `build` locally and fix any failures. |
| "We'll enable `NullAway:JSpecifyMode` later" | Without `option("NullAway:JSpecifyMode", "true")`, NullAway misreads Spring 4's `@NullMarked`/`@Nullable` contracts and hides null bugs. |
| "`spring-boot-starter-test` covers everything" | Boot 4 modularized test auto-configuration; missing `spring-boot-starter-webmvc-test` (or sibling `*-test` starters) breaks `@WebMvcTest` and `@AutoConfigureMockMvc`. |
| "We kept `spring-boot-properties-migrator` in prod" | The migrator is temporary for discovery only; remove it once properties are updated and re-run `test` and `build`. |
| "We removed the skills before running the build" | Never remove `improving-project-setup`, `standardizing-spring-boot-repo`, or `spring-boot-4-migration` until after unit tests and `build` succeed. |
