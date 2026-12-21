# ai-skills

Personal collection of reusable AI agent skills.

## Available Skills

- **standardizing-spring-boot-repo** — Refactor, modernize, or onboarding-proof a Java/Gradle Spring Boot service with Docker Compose, CI, Dependabot, environment templates, and documentation.
- **spring-boot-3-migration** — Migrate a Maven-based Spring Boot 3.x project to Gradle (Groovy DSL), Java 25, and Spring Boot 3.5.x as a stepping stone before upgrading to Spring Boot 4.x.
- **spring-boot-4-migration** — Upgrade Spring Boot 3.5 applications to Spring Boot 4.2 systematically with pre-migration unit tests, modular starters, Jackson 3, NullAway JSpecify mode, and post-verification cleanup.

## Installation

Install all skills together:

```bash
npx skills add Elleined/ai-skills -s standardizing-spring-boot-repo spring-boot-3-migration spring-boot-4-migration -y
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
- **spring-boot-3-migration**
  ```bash
  npx skills add Elleined/ai-skills -s spring-boot-3-migration -y
  ```
- **spring-boot-4-migration**
  ```bash
  npx skills add Elleined/ai-skills -s spring-boot-4-migration -y
  ```
