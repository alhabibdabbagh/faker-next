# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Faker is a popular fake data generator library (v10, next branch) that generates realistic-looking fake data for testing and development. The library provides 20+ modules (person, location, date, finance, etc.) with support for 70+ locales and comprehensive TypeScript support.

## Common Commands

### Build & Setup
```bash
pnpm install                  # Install dependencies
pnpm run build                # Build the distribution (tsdown)
pnpm run preflight            # Full quality check (install → generate → format → lint → build → test → ts-check)
```

### Development
```bash
pnpm run generate:locales     # Regenerate locale files (required after locale data changes)
pnpm run generate:api-docs    # Regenerate API documentation
pnpm run format               # Format code with Prettier
pnpm run lint                 # Lint with ESLint
pnpm run ts-check             # Type-check without emitting
```

### Testing
```bash
pnpm run test                              # Run all tests (Vitest)
pnpm run test:update-snapshots             # Run tests and update snapshots
pnpm run coverage                          # Generate coverage report (see coverage/index.html)
pnpm run integration-test                  # Run integration tests (vitest.it-config.ts)
```

### Documentation
```bash
pnpm run docs:dev              # Run docs with live reload (generates API docs and locales first)
pnpm run docs:build            # Build static docs
pnpm run docs:serve            # Serve built docs on port 5173
pnpm run docs:test:e2e:open    # Run Cypress tests in interactive mode
```

## Architecture

### Core Structure
- **`src/faker.ts`** — Main Faker class: composition of all 20+ modules (person, location, date, etc.)
- **`src/simple-faker.ts`** — Base class with core randomization and locale logic
- **`src/core.ts`** — Core Faker initialization (FakerCore, randomizer setup, locale resolution)
- **`src/modules/`** — Individual feature modules (airline, animal, book, color, commerce, company, database, date, finance, food, git, hacker, helpers, image, internet, location, lorem, music, person, phone, science, system, vehicle, word)
- **`src/definitions/`** — Locale-agnostic module definitions (types and interfaces for data structure)
- **`src/locale/`** — Pre-built locale instances (fakerEN, fakerDE, etc.) and base locale definition
- **`src/locales/`** — Actual locale data (generated from `src/locale/` → auto-generated during build)
- **`src/internal/`** — Utilities (locale-proxy, seed, mersenne, date helpers, deprecated warnings, etc.)
- **`src/errors/`** — Custom error handling (FakerError)
- **`src/distributors/`** — Random distribution strategies (uniform, exponential)

### Key Patterns

**Modules:** Each module (e.g., PersonModule, LocationModule) extends ModuleBase and is injected with a Faker instance, giving it access to the randomizer and locale data.

**Locale System:** 
- Locales are defined in `src/locale/*.ts` files (e.g., `src/locale/en.ts`, `src/locale/de.ts`)
- Locale data can be merged/customized: `new Faker({ locale: [de_CH, de] })` — de_CH falls back to de
- Pre-built instances (fakerDE, fakerFR) are exported from `src/index.ts`
- After changing locale files in `src/locale/`, run `pnpm run generate:locales` to auto-generate the dist locale files

**Definitions:** Plain objects/arrays/strings containing the actual data (names, cities, etc.). Located in `src/definitions/` and separated by locale in `src/locales/`.

### Build & Export
- Built with **tsdown** (see `tsup.config.ts`)
- Outputs: `dist/index.js`, `dist/index.d.ts`, and per-locale exports (`dist/locale/*.js`)
- ESM-first, sideEffects-free
- Snapshot tests validate deterministic output with seeded randomization

## Testing Philosophy

Faker uses two test patterns:
1. **Fixed Seeded Tests** — Deterministic snapshots (seeded runs must return same results). Use `seededTests(faker, 'module', ...)` helper.
2. **Random Seeded Tests** — Validate behavior across random ranges (e.g., date bounds, number ranges).

When adding new methods, test all parameter combinations: no args, single param, all params, edge cases.

## Locale Data Rules

- Faker must not contain copyrighted materials
- Facts (names, cities) aren't copyrighted, but compilations are — source from multiple origins, don't copy single lists directly from Wikipedia/government sites
- After adding/updating locale data, always run `pnpm run generate:locales`
- Keep PR changes focused to one module when possible (person, location, etc.) for easier review

## Pre-commit Checklist

Run `pnpm run preflight` before every PR to catch issues early. This runs install → generate → format → lint → build → test → ts-check in sequence.
