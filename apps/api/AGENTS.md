# API engineering instructions

Follow the repository-root [AGENTS.md](../../AGENTS.md) and canonical [PROJECT_BLUEPRINT.md](../../PROJECT_BLUEPRINT.md). This file adds API-specific guidance; it does not replace the learning workflow or approved stack.

- This is the SecureCloud Enterprise NestJS modular-monolith API, using synthetic data only. PostgreSQL, Redis and Keycloak/OIDC integrations follow the approved roadmap and acceptance requirements.
- The learner runs implementation, package, test and Git commands; the assistant inspects code and maintains Markdown. Explain the purpose of each new command and verify results before advancing.
- Keep bootstrap, modules, controllers and services understandable. Cover changed behavior with focused tests; retain authorization, validation, transfer consistency and redaction requirements as features are added.
- Review current official NestJS documentation and actual dependency versions before selecting APIs. A template's optional package recommendations are not approved architecture decisions.
- Keep local development exposure restricted as taught; verify listener addresses before runtime testing. Never introduce an exposed authentication bypass or real customer data.
- Deployment uses the root blueprint's reviewed cloud/IaC/CI/GitOps phases. Do not configure or invoke optional hosted deployment/observability services or create service credentials merely because a generator advertises them.
- Document verified setup/run/test results in the root project documents and this app's README when appropriate. Planned controls and generated sample tests are not evidence of working features.
