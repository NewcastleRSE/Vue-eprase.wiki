## What this repository does

This is the **Strapi 5 backend for ePRaSE**—the ePrescribing Risk and Safety Evaluation tool. It exposes APIs used by a separate Vue 3 client to assess NHS Trust ePrescription services. It stores the assessment data and related records, with PostgreSQL as the configured default database; test setup uses SQLite. The project’s overview is in [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/README.md`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/README.md ).

## How it is organized

- **`src/api/`** — Strapi content types and API behavior, organized by resource. Most resources have a schema, controller, routes, and service. The assessment domain connects institutions, e-prescribing services, patients, systems, scenarios, and configuration errors; see [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/api/assessment/content-types/assessment/schema.json`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/api/assessment/content-types/assessment/schema.json ).
- **`src/index.ts`** — application lifecycle hooks: registers document-service audit behavior, and bootstraps development data and permissions.
- **`src/middlewares/`, `src/policies/`, and API-specific policy/middleware folders** — cross-cutting request behavior, authentication/authorization, and customized data handling. For example, [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/middlewares/auditLogging.ts`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/middlewares/auditLogging.ts ) records assessment creator/updater emails and computes patient dates of birth.
- **`config/`** — Strapi server, database, API, middleware, admin, and plugin configuration. The database is selected through environment variables in [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/config/database.ts`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/config/database.ts ).
- **`tests/`** — Jest and Supertest tests, including API tests. [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/TESTING.md`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/TESTING.md ) describes the test setup.
- **`src/json/`** — JSON data and permissions files used by the application.
- **`Dockerfile` and `.github/workflows/`** — Docker image build and staging/production deployment workflows.

## Main entry points

- Run `npm run develop` for Strapi development mode, `npm run start` to start the server, `npm run build` to build, or `npm test` to run Jest. These scripts are declared in [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/package.json`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/package.json ).
- Strapi loads API routes, schemas, and controllers from `src/api/`; individual resources can extend generated core behavior with custom routes. For example, the assessment router adds checklist and practice endpoints in [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/api/assessment/routes/assessment.ts`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/api/assessment/routes/assessment.ts ).
- `src/index.ts` is the custom application lifecycle entry point; `config/server.ts` sets the host and port.

## Suggested reading path

1. [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/README.md`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/README.md ) — project purpose and system context.
2. [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/package.json`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/package.json ) — dependencies and commands.
3. [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/config/database.ts`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/config/database.ts ) and [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/config/plugins.ts`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/config/plugins.ts ) — persistence and authentication/session configuration.
4. The assessment schema, router, and controller under [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/api/assessment/`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/api/assessment/ ) — a representative API feature.
5. [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/index.ts`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/index.ts ) and [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/middlewares/auditLogging.ts`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/src/middlewares/auditLogging.ts ) — custom lifecycle and data behavior.
6. [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/TESTING.md`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/TESTING.md ) and [`/home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/tests/global-setup.js`]( /home/runner/work/epraseStrapiStagingProd/epraseStrapiStagingProd/tests/global-setup.js ) — how tests initialize Strapi.