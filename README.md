# ai-skills

Personal collection of reusable AI agent skills.

## Available Skills

- **standardizing-spring-boot-repo** — Migrate a Maven-based Spring Boot 3.x project to Gradle (Groovy DSL), Java 25, and Spring Boot 3.5.x, and refactor, modernize, or onboarding-proof a Spring Boot service with a single-stage `eclipse-temurin:25-jdk-alpine` Dockerfile, JAR-only `.dockerignore`, Docker Compose, CI, Dependabot, CORSConfig, environment templates, documentation, GitHub topics, and SonarQube Cloud (removing `sonar-project.properties` if present).
- **spring-boot-4-migration** — Upgrade Spring Boot 3.5 applications to Spring Boot 4.2 systematically with modular starters, Jackson 3, and NullAway JSpecify mode (without adding `org.jspecify:jspecify` to `build.gradle`).
- **java-typescript-tests** — Add or enhance strictly type-safe Java and TypeScript unit tests (happy, edge, validation, and serialization cases, leaving valid existing tests untouched) and 1–2 feature-flow integration tests using Arrange–Act–Assert and argument matchers.
- **code-review-improvements** — Audit existing code and implementations to list actionable changes and improvements with clear reasons, explicitly flagging high-complexity or unnecessary code to remove and simplify (read-only until approved).

## Installation

Install all skills together:

```bash
npx skills add Elleined/ai-skills -s standardizing-spring-boot-repo spring-boot-4-migration java-typescript-tests code-review-improvements -y
```

Or install all interactively:

```bash
npx skills add Elleined/ai-skills
```

Install each skill individually:

- **standardizing-spring-boot-repo**
  ```bash
  npx skills add Elleined/ai-skills -s standardizing-spring-boot-repo -y
  ```
- **spring-boot-4-migration**
  ```bash
  npx skills add Elleined/ai-skills -s spring-boot-4-migration -y
  ```
- **java-typescript-tests**
  ```bash
  npx skills add Elleined/ai-skills -s java-typescript-tests -y
  ```
- **code-review-improvements**
  ```bash
  npx skills add Elleined/ai-skills -s code-review-improvements -y
  ```
