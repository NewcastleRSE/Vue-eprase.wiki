## What it does

This repository contains the **Vue 3 single-page client for ePRaSE**, the ePrescribing Risk and Safety Evaluation tool. ePRaSE helps NHS Trusts assess electronic prescribing systems using patient records and prescribing scenarios, then presents assessment results. It communicates with a separate Strapi API backed by PostgreSQL; the API itself is not in this repository.

The client supports user login and registration, multi-step adult or paediatric assessments, a practice mode, printable reports, and a reporter dashboard with assessment progress and data exports.

## How it is organized

- `/home/runner/work/Vue-eprase/Vue-eprase/src/components/` — screens and reusable Vue components. The assessment is assembled from step components such as `AssessmentSelection.vue`, `AssessmentPatientBuild.vue`, `AssessmentScenario.vue`, and `AssessmentFinalReport.vue`; practice-specific components are in `practice/`.
- `/home/runner/work/Vue-eprase/Vue-eprase/src/stores/` — Pinia state and API-facing actions. The stores handle authentication, assessment and practice state, app settings, and shared API calls. Several stores persist state in browser storage.
- `/home/runner/work/Vue-eprase/Vue-eprase/src/helpers/` — shared utilities, audit hooks, and domain constants, including mitigation scoring in `common.js`.
- `/home/runner/work/Vue-eprase/Vue-eprase/src/assets/` — styles, images, and CSV reference data.
- `/home/runner/work/Vue-eprase/Vue-eprase/nginx/`, `/home/runner/work/Vue-eprase/Vue-eprase/Dockerfile`, and `/home/runner/work/Vue-eprase/Vue-eprase/.github/workflows/` — deployment and CI configuration.

## Main entry points

- `/home/runner/work/Vue-eprase/Vue-eprase/public/index.html` is the HTML shell.
- `/home/runner/work/Vue-eprase/Vue-eprase/webpack.config.js` sets `src/main.js` as the bundle entry and configures the build.
- `/home/runner/work/Vue-eprase/Vue-eprase/src/main.js` creates the Vue app, installs Pinia, Vue Router, Axios, and Vueform, then mounts the app.
- `/home/runner/work/Vue-eprase/Vue-eprase/src/App.vue` renders the router view.
- `/home/runner/work/Vue-eprase/Vue-eprase/src/router/index.js` maps URLs to screens and applies the login check.

## Suggested reading path

1. `/home/runner/work/Vue-eprase/Vue-eprase/README.md` — purpose and system context.
2. `/home/runner/work/Vue-eprase/Vue-eprase/src/main.js` and `/home/runner/work/Vue-eprase/Vue-eprase/src/router/index.js` — app setup, routes, and authentication flow.
3. `/home/runner/work/Vue-eprase/Vue-eprase/src/components/AppWelcome.vue` — public landing page.
4. `/home/runner/work/Vue-eprase/Vue-eprase/src/components/Assessment.vue` — the main assessment workflow.
5. `/home/runner/work/Vue-eprase/Vue-eprase/src/stores/assessment.js` and `/home/runner/work/Vue-eprase/Vue-eprase/src/stores/root.js` — assessment state and API interactions.
6. `/home/runner/work/Vue-eprase/Vue-eprase/src/helpers/common.js` — patient/scenario constants and mitigation scoring.
7. `/home/runner/work/Vue-eprase/Vue-eprase/src/components/AppDashboard.vue` and `/home/runner/work/Vue-eprase/Vue-eprase/src/components/AssessmentPractice.vue` — reporter and practice workflows.

For local development and production build commands, see the `dev` and `build` scripts in `/home/runner/work/Vue-eprase/Vue-eprase/package.json`.