# API Test Framework

## Overview

This document outlines the testing framework for the ePRaSE Strapi 5 back-end. The framework provides automated, end-to-end integration test coverage for all Content API routes, Document Service operations, and core internal platform capabilities (Role, Admin, and User Permissions).

We use **Jest** (what to run and whether it passes) in conjunction with **Supertest** (virtual API client sending HTTP requests into Strapi).

The tests use an in-memory SQLite database (`:memory:`), which gets constructed according to the various content types schema when Strapi boots up in test mode (`tests/helpers/global-setup.js`) and destroyed at the end of the tests (`tests/helpers/global-teardown.js`).

Tests are named after the Strapi content types they're testing, with a 'test.js' extension, and are stored in the tests/api directory. So there's `tests/api/allergy.test.js`, `tests/api/assessments.test.js`, etc. There's no consistent convention regarding the use of the singular or plural form of the content type, but the names don't matter much except they ought to indicate the purpose and must include the extension 'test.js'.

Useful helper functions, e.g., that set permissions for a given content type or reset the database before each test suite (to avoid potential uniqueness violations), are in `tests/helpers/strapi.js`.

The main test code is in `tests/helpers/suiteFactory.js`, which is a central test template that is used by all content-type tests, while those that don't fit the mold (admin and up-user tests) have customized suites.

Also, some of the relationship-heavy content types (e.g., assessments, patients) have additional custom linkage and relationship tests that run after the standard suite completes.

## Coverage per Content Type:

* **Unauthenticated Requests:** Verifies that endpoints reject unauthorized calls (403 Forbidden).
* **Invalid Tokens:** Confirms that corrupt or malformed JWTs return 401 Unauthorized.
* **Read-Only HTTP Access:** Verifies that users with 'read' scope can fetch lists/items but are blocked (403) from changes (POST/PUT/DELETE).
* **Full CRUD HTTP Access:** Tests sequential creation (POST), post-write retrieval (GET), mutation (PUT), and deletion (DELETE) using documentId references.
* **Internal Document Service:** Bypasses HTTP to directly execute and verify create, findMany, findOne, update, and delete against strapi.documents('api::<content>.<content>').

## Example Implementation
To add full testing coverage for a new content type, `create tests/api/<type>.test.js`:

```javascript
// tests/api/allergy.test.js
const { runStandardContentSuite } = require('../helpers/suiteFactory');

runStandardContentSuite({
    contentType: 'allergy',
    endpoint: '/api/allergies',
    createPayload: { allergy: 'Penicillin', allergy_code: 'TEST-P1' },
    updatePayload: { allergy: 'Nitrofurantoin' },
});
```

***Pro tip:*** Be sure to include all fields **required** by the content type in your `createPayload` object!

## The Exceptions

There are some tests that don't conform to the `SuiteFactory` template, so there are bespoke suites for those.

### Admin and UP-Users

`admin-users.test.js` / `admin-roles.test.js` / `admin-permissions.test.js`: Tests internal `/admin/*` routes, verifying that standard public JWTs cannot access administrative resources, and validating JSONB payload schema operations directly against the query engine (`strapi.db.query('admin::*')`).

`up-users.test.js` / `up-roles.test.js` / `up-permissions.test.js`: Tests core user registration, `/api/users/me` sessions, and dynamic permission modifications under `plugin::users-permissions`.

### Links and Relationships

The following four content-types have extensive join-table relationships, and taken together they cover all the *_lnk tables: *assessments*, *patients*, *scenarios*, and *scenario-data*. 

Their test suites first invoke the standard `runStandardContentSuite` battery and then execute relationship integrity tests. These extra tests generate parent/child entities, pass the resulting arrays of IDs into Strapi's internal document handlers to populate the join tables, test relational updates/disconnections, and verify that no orphan rows or foreign key deadlocks remain behind.

## Running the Tests

To run all the tests inside the Docker container:

```bash
docker compose exec server npm test
```

To run a single test suite in isolation:

```bash
docker compose exec server npm test -- tests/api/allergy.test.js
```

You can also run multiple selected suites, e.g.:

```bash
docker compose exec server npm test -- tests/api/allergy.test.js tests/api/patients.test.js tests/api/mitigations.test.js
```

## GitHub Actions Pipeline

Note: As I write this, so far this part hasn't been done yet, but: The test framework should be integrated into .github/workflows/build.yml as part of the deployment process. The runner would execute npm test before building Docker images or pushing to the Registry, ensuring broken code or schemas abort the workflow before hitting a server.

