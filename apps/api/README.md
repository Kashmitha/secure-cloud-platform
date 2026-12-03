# SecureCloud Enterprise API

NestJS application starter for the fictional financial-services platform. The repository-root [blueprint](../../PROJECT_BLUEPRINT.md) defines the approved scope; [progress](../../PROJECT_PROGRESS.md) records verified work.

## Current verified state

The TypeScript/CommonJS starter and Jest test files are present. Application dependencies are installed and the npm dependency tree/lockfile have been inspected. The initial audit reported 18 moderate findings; reviewed parent-scoped overrides now produce zero known findings in full and runtime-only audits (exit 0). Build and lint pass; unit, end-to-end and coverage runs each pass one suite/one test. Overall statement coverage is 54.16%. Compiled server behavior is verified: loopback GET / returns 200/Hello World!, an unknown route returns 404, and shutdown releases the listener. A clean npm ci installation preserved the lockfile hash; build/lint/unit/E2E/coverage and both audits passed afterward. API baseline merged through PR #18 (9acc6f0). No customer accounts, transfers, database, Redis, identity integration or deployment is implemented.

## Source map

- `src/main.ts` creates the Nest application and configures its listener.
- `src/app.module.ts` connects the root controller and service.
- `src/app.controller.ts` declares the sample GET route.
- `src/app.service.ts` returns the sample response.
- `src/app.controller.spec.ts` and `test/app.e2e-spec.ts` contain the generated sample cases; each suite has passed one test.
- `package.json` declares application/development dependencies and scripts.

## Setup and validation status

The root `.nvmrc` records Node 24.21.0; the learner verified Linux npm 11.19.0 under nvm. The optional generated Mau deployment helper was removed before installation. package-lock.json records the resolved tree; node_modules stays ignored. Nest packages resolved to 12.6.3, TypeScript to 6.0.3, Jest to 30.5.2 and ts-jest to 29.4.15. The subsequent full audit failed with 18 moderate reported findings. Affected copies inspected in the lockfile are marked development-only. The learner applied reviewed parent-scoped fixed-version overrides and both full/runtime audits now return zero known findings/exit 0. Jest remains 30.5.2; affected glob resolves to 14.0.6 and test-exclude minimatch to 11.0.10. Build, lint, unit/E2E tests and actual coverage instrumentation passed after these overrides. This validates the starter use, not every possible dependency API. The watcher source-build script is explicitly denied through allowScripts; npm reports no unreviewed scripts. The matching Linux prebuilt package is present; watch mode is untested. No vulnerability-free claim is made.

Verified from this directory: npm run build, npm run lint, npm test -- --runInBand, npm run test:e2e -- --runInBand and npm run test:cov -- --runInBand. Tests cover the sample response only. PORT=3000 npm run start:prod was verified with ss showing 127.0.0.1:3000; requests to / and /not-a-route returned HTTP 200 and 404. Stop with Ctrl+C and verify the listener disappears. These checks validate only the starter, not financial behavior. Do not run deployment commands or configure hosted telemetry from starter-template suggestions. The canonical observability and delivery tools remain in the root blueprint.

## Reinstall validation

From apps/api, npm ci reconstructs dependencies from package-lock.json. On 2026-12-02 the lock SHA-256 stayed unchanged and the documented build/test/audit checks passed afterward. The saved watcher deny policy remained active. Use the root project guide for checkpoint review and current limitations.

## Liveness

`GET /health/live` returns HTTP 200 with `{"status":"ok"}` and checks only that the API responds. It does not query PostgreSQL or Redis; dependency readiness is a later task. Build, lint, unit/E2E tests and a loopback HTTP request passed on 2026-12-03. The learner confirmed the server was stopped after the check.
