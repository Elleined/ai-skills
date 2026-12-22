---
name: playwright-setup
description: >-
  Automatically sets up and verifies Playwright E2E testing in a frontend or web project.
  Use this skill when installing Playwright from scratch, configuring `playwright.config.ts`
  alongside an existing unit test runner, adding npm scripts and `.gitignore` entries,
  updating `AGENTS.md`, or establishing baseline E2E spec conventions.
---

# Playwright E2E Setup

This skill guides you through setting up Playwright end-to-end testing in any JavaScript or
TypeScript web project, keeping E2E specs isolated from unit tests and configuring sensible
defaults for local development and CI.

## 0. Inspect the Project First

Before making changes, inspect the repository to detect:

- **Package manager**: check lockfiles (`package-lock.json` → `npm`, `pnpm-lock.yaml` → `pnpm`,
  `yarn.lock` → `yarn`, `bun.lock`/`bun.lockb` → `bun`).
- **Dev server command & URL/port**: check `package.json` scripts (e.g. `dev`, `start`) and
  framework config (e.g. Vite `5173`, Next.js/CRA `3000`, Angular `4200`).
- **Unit test runner**: check `package.json` and config files (e.g. `vitest.config.*`,
  `jest.config.*`).
- **Existing Playwright files**: check whether `@playwright/test`, `playwright.config.*`,
  `e2e/`, or `tests/` already exist.
- **CI configuration**: check `.github/workflows/` (or equivalent) to see if tests already run
  in CI.
- **Agent instructions**: check whether `AGENTS.md` exists at the repository root.

## 1. Prerequisites & Installation

Install `@playwright/test` as a dev dependency (if not already present) and install browser
binaries using the project's package manager:

```bash
npm install -D @playwright/test
npx playwright install
```

Replace `npm`/`npx` with the equivalent commands for the detected package manager (`pnpm`,
`yarn`, or `bun`).

> **Note:** Check whether `@playwright/test` is already in `package.json` before installing.
> Respect any repository policy requiring confirmation before adding new dependencies.

## 2. Directory Convention (`e2e/` instead of `tests/`)

Keep all Playwright specs in `e2e/` rather than `tests/` so unit test runners do not pick up
E2E specs.

- **Vitest**: ensure `vitest.config.*` excludes `e2e/**` from test discovery:
  ```ts
  exclude: [...configDefaults.exclude, 'e2e/**']
  ```
- **Jest**: ensure `jest.config.*` ignores `e2e/`:
  ```ts
  testPathIgnorePatterns: ['/node_modules/', '/e2e/']
  ```
- If `npx playwright init` generated a `tests/` folder with Playwright specs, move or rename
  those specs into `e2e/` (do not overwrite or move existing unit tests).

## 3. Configure `playwright.config.ts`

Create or update `playwright.config.ts` at the repository root (or `.js`/`.mjs` if the project
does not use TypeScript) with:

- `testDir: './e2e'`
- `fullyParallel: true`
- `forbidOnly: !!process.env.CI`
- `retries: process.env.CI ? 2 : 0`
- `workers: process.env.CI ? 1 : undefined`
- `reporter: 'html'`
- `use.baseURL`: the detected local dev server URL (e.g., `'http://localhost:5173'`)
- `use.trace: 'on-first-retry'`
- Projects: `chromium` (`Desktop Chrome`), `firefox` (`Desktop Firefox`), `webkit` (`Desktop Safari`)
- `webServer`:
  ```ts
  webServer: {
    command: '<dev server command, e.g. npm run dev>',
    url: '<dev server URL, e.g. http://localhost:5173>',
    reuseExistingServer: !process.env.CI,
  },
  ```

## 4. Add `package.json` Scripts

Ensure these scripts are present in `package.json`:

```json
"test:e2e": "playwright test",
"test:e2e:ui": "playwright test --ui",
"test:e2e:headed": "playwright test --headed"
```

## 5. Update `.gitignore`

Append these entries to `.gitignore` (skipping any that already exist):

```gitignore
# Playwright
/test-results/
/playwright-report/
/blob-report/
/playwright/.cache/
/playwright/.auth/
# Playwright CLI output (may contain credentials)
.playwright-cli/
```

## 6. Optional: Playwright CLI Config

If using `playwright-cli` on Windows with installed Microsoft Edge, create
`.playwright/cli.config.json`:

```json
{
  "browser": {
    "browserName": "chromium",
    "launchOptions": {
      "channel": "msedge"
    }
  }
}
```

Skip this step if the project does not use `playwright-cli` or is not targeting Edge on Windows.

## 7. Update `AGENTS.md`

If `AGENTS.md` exists at the repository root, update it to reflect the Playwright setup:

1. **Tech Stack & Environment**: add `@playwright/test` with the installed version.
2. **Commands**: add:
   `- E2E test (Playwright): <pkg-manager> run test:e2e (specs in e2e/, configured in playwright.config.ts)`
3. **CI / Gotchas**: note whether the existing CI pipeline runs `test:e2e` (and any other checks
   such as lint or unit tests).
4. **Definition of Done** (if present): add a note to run `test:e2e` for end-to-end
   verification when relevant.

## 8. Spec Writing Conventions

When creating an initial smoke spec or onboarding E2E tests in `e2e/`:

- **Use relative paths**: rely on `baseURL` (e.g., `await page.goto('/')`,
  `await page.goto('/login')`).
- **Mock API calls with `page.route()`**: stub backend endpoints instead of calling live
  services or storing real credentials in specs.
- **Seed auth state via `page.addInitScript()`**: write any required auth token or state to
  `localStorage` / `sessionStorage` before navigation when testing authenticated routes.
- **Replace placeholder specs**: if `e2e/example.spec.ts` targets `playwright.dev`, replace or
  remove it once app-specific specs are in place.

## 9. Verification

Run these commands to confirm the setup works cleanly (adapting `npm`/`npx` to the project's
package manager):

1. Verify Playwright discovers only `e2e/` specs:
   ```bash
   npx playwright test --list
   ```
2. Run a targeted spec against Chromium:
   ```bash
   npx playwright test e2e/<spec-file>.spec.ts --project=chromium
   ```
3. Run the full E2E suite:
   ```bash
   npm run test:e2e
   ```
4. If the project has a unit test runner (e.g. Vitest or Jest), run it to confirm `e2e/` is
   excluded (for example, `npm run test:unit -- --run` or `npm test`).
