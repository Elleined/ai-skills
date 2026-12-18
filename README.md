# ai-skills

Personal collection of reusable AI agent skills.

## Available Skills

- **improving-project-setup** — Audit or improve a project's reliability, onboarding, or setup—especially for non-technical users, new teammates, or first-time contributors.
- **standardizing-spring-boot-repo** — Refactor, modernize, or onboarding-proof a Java/Gradle Spring Boot service with Docker Compose, CI, Dependabot, environment templates, and documentation.
- **spring-boot-4-migration** — Upgrade Spring Boot 3.5 applications to Spring Boot 4.2 systematically with pre-migration unit tests, modular starters, Jackson 3, NullAway JSpecify mode, and post-verification cleanup.

## Installation

Install all skills together:

```bash
npx skills add Elleined/ai-skills -s improving-project-setup standardizing-spring-boot-repo spring-boot-4-migration -y
```

Or install all interactively:

```bash
npx skills add Elleined/ai-skills
```

Install each skill individually:

- **improving-project-setup**
  ```bash
  npx skills add Elleined/ai-skills -s improving-project-setup -y
  ```
- **standardizing-spring-boot-repo**
  ```bash
  npx skills add Elleined/ai-skills -s standardizing-spring-boot-repo -y
  ```
- **spring-boot-4-migration**
  ```bash
  npx skills add Elleined/ai-skills -s spring-boot-4-migration -y
  ```
