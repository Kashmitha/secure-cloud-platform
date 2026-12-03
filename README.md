# SecureCloud Enterprise

**Enterprise Secure Cloud-Native Platform — a hands-on DevSecOps and platform engineering portfolio project**

> **Status:** Phase 00 workspace/documentation baseline complete; Phase 01 architecture/threat-model design complete through PR #13; Phase 02 developer foundations complete; Phase 03 NestJS starter dependencies installed; full/runtime dependency audits report zero known findings after scoped tooling overrides; build, lint, unit/E2E tests and coverage pass; compiled API loopback HTTP checks pass; clean lockfile reinstall and repeated checks pass; API baseline merged through PR #18 (9acc6f0); minimal liveness endpoint implemented and verified locally. The components below describe the **planned target** unless explicitly marked implemented. Verified evidence is recorded as milestones are completed.

## The challenge

A fictional financial services provider needs to release changes frequently without compromising security, reliability or traceability. The platform includes customer authentication, synthetic accounts, simulated transactions, notifications, audit events and restricted administrative actions. The goal is to **design, build, secure, deploy, observe and recover** the complete platform using modern DevSecOps practices.

**This is a learning/portfolio system.** It does not process real payments or store real customer information.

## Target capabilities

- Secure API and synthetic financial-services workflows.
- Reproducible local development and AWS infrastructure.
- Containerized application, Kubernetes orchestration and Helm packaging.
- CI validation, GitOps deployments, policy enforcement and supply-chain verification.
- OIDC identity, secrets management, least-privilege cloud access and security scans.
- Metrics, logs, traces, alerts, autoscaling, backup and recovery exercises.
- Reproducible setup, engineering documentation, Git history and validated evidence.

## Technology stack (planned)

| Area | Stack |
|---|---|
| Application | NestJS (default; Spring Boot only by an approved ADR), PostgreSQL, Redis |
| Developer tooling | Git, Python, Bash, pre-commit |
| CI | GitHub Actions; Jenkins comparison |
| AWS | VPC, EC2, IAM, EKS, ECR, S3 |
| Infrastructure | Terraform, Ansible |
| Containers / orchestration | Docker, BuildKit, Kubernetes, Helm |
| GitOps / networking | Argo CD, AWS Load Balancer Controller, Ingress or Gateway API |
| Identity / secrets | Keycloak, OIDC, AWS Secrets Manager, External Secrets Operator |
| Policy / scanning | Kyverno or OPA Gatekeeper; Semgrep, Trivy, Checkov, Gitleaks |
| Supply chain | Syft, Cosign, SBOM |
| Observability / reliability | Prometheus, Grafana, Loki, OpenTelemetry, HPA, PDB, backups and recovery drills |

## High-level architecture (target, not yet deployed)

```mermaid
flowchart LR
  Client[Demo Client] --> Ingress[HTTPS / Ingress]
  Ingress --> API[Financial Services API]
  API --> DB[(PostgreSQL)]
  API --> Cache[(Redis)]
  API --> Auth[Keycloak / OIDC]
  Dev[Developer] --> CI[GitHub Actions]
  CI --> Registry[ECR / Image Registry]
  CI --> Desired[Reviewed desired-state Git]
  Desired --> GitOps[Argo CD]
  Registry -->|runtime image pull| API
  GitOps --> API
  API --> Telemetry[OpenTelemetry / Prometheus / Loki / Grafana]
```

See [`PROJECT_BLUEPRINT.md`](PROJECT_BLUEPRINT.md) for the canonical scope and approved architecture. Architecture diagrams will be revised to match actual implementation.

## Implementation status

| Milestone | Status |
|---|---|
| Phase 00 workspace and documentation baseline | Complete; PRs #2/#3 merged; Linux Git and WSL editor verified; local main synchronized at 2cb63f9 |
| Phase 01 business architecture | Complete: design approved 2026-11-12, published as f8e3f3c through PR #13, merge a3ad424 locally verified; no application implementation. |
| Phase 02 developer foundations | Complete 2026-11-22: tooling, networking and local pre-commit baseline/defect tests verified; Git-triggered hook invocation observed with no staged files; PRs #14–#17 merged. Original 33f99c4 hook output unavailable; no claim it checked staged files. |
| API and local containers | NestJS TypeScript starter exists in apps/api; dependencies installed and lockfile inspected; scoped dependency remediation produced clean full/runtime audit reports; build/lint/unit/E2E/coverage pass for the sample starter; live loopback HTTP checks pass; clean lockfile reinstall validated; API baseline merged through PR #18 (9acc6f0). No container implementation. |
| AWS and Terraform | Not verified |
| Kubernetes, Helm and GitOps | Not verified |
| Identity, secrets and policy | Not verified |
| Security and supply-chain controls | Not verified |
| Observability and recovery | Not verified |

For the current verified state, see [`PROJECT_PROGRESS.md`](PROJECT_PROGRESS.md).

## Phase 01 design review

The consolidated design in [ENGINEERING_GUIDE.md](ENGINEERING_GUIDE.md#phase-01-consolidated-design-review--remaining-requirements-architecture-and-threats) contains permissions, data/delivery diagrams, decision records, acceptance-test mapping and an initial threat register. The learner approved it on 2026-11-12; PROJECT_BLUEPRINT.md v1.1.0 records the authoritative accepted summary. Controls remain unimplemented and unverified; published through [PR #13](https://github.com/Kashmitha/secure-cloud-platform/pull/13), merge a3ad424 verified in local Git history. Related concepts share one milestone checkpoint.

## Getting started

**Prerequisites (initial stage):** Windows 11 with WSL2 Ubuntu, Git and VS Code with WSL support. Other tools are installed as required by the corresponding phase.

```bash
# Open the actual Linux repository path (adjust if different).
cd ~/devsecops-mastery/01-secure-cloud-platform

# Verify the workspace and repository before changing anything.
pwd
git status
git branch --show-current
```

**Application start commands:** Not yet established. Do not assume `docker compose up`, `npm run start`, Helm installs or cloud deployment commands work until implemented and verified. This section must be updated with tested commands, prerequisites, ports, environment variable names (not values), validation and teardown instructions as components become operational.

## Local developer checks (published and verified)

Run from the project root; Python 3 and Bash are prerequisites. No third-party Python packages required.

```bash
# Human-readable tool discovery; executable mode is committed.
./scripts/check-environment.sh

# Machine-readable executable paths as JSON.
python3 scripts/report-environment.py
```

Both normal cases were verified by the learner with exit 0. Append `securecloud_missing_tool_123` to either command for the verified failure drill: Bash prints an error; Python reports `null`; both return 1. Check `echo $?` immediately afterward.

These scripts discover Git/Python and optional named tools; they do not execute discovered tools or validate versions, service health, credentials or application readiness. Local tests/source review passed; [PR #14](https://github.com/Kashmitha/secure-cloud-platform/pull/14) merged as bb2e9c8. [PR #15](https://github.com/Kashmitha/secure-cloud-platform/pull/15) corrected its tracked Bash mode to 100755; merge 3a90475 and working execute permission are verified. Script content is unchanged. No fresh-clone test performed. Phase 02 networking command exercises are verified; evidence published through [PR #16](https://github.com/Kashmitha/secure-cloud-platform/pull/16), merge be5ba1f verified; pre-commit 4.7.0 is available in the ignored .venv; the six configured hooks are installed locally and baseline checks passed. Controlled whitespace rejection/fix/re-run passed; config published through [PR #17](https://github.com/Kashmitha/secure-cloud-platform/pull/17), merge cf37e50; automatic hook invocation was observed on a later empty-index commit attempt; all checks skipped because no files were staged. Prior full-file manual runs validate content checks.

## Local pre-commit checks (published and validated)

Prerequisites: Python 3.11+ and Git; current WSL validation used Python 3.14.4. From the project root, reproduce the development environment and install this clone's hook:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/pre-commit validate-config
.venv/bin/pre-commit install
.venv/bin/pre-commit run --all-files
```

The tool is pinned to 4.7.0 and upstream hooks to v6.0.0. Configured checks cover YAML/Python syntax, final newlines, trailing whitespace, common private-key patterns and shebang executable status. Baseline runs passed; a synthetic trailing-space fixture was fixed with exit 1 and passed on rerun with exit 0, then removed. Fresh environment recreation was not separately repeated.

`--all-files` checks tracked files: stage new files or explicitly use `--files` to include them. Review any fixer edits, restage intended changes and rerun before committing. `.venv` stays ignored; `.git/hooks` is local and must be installed per clone. These local, bypassable checks complement future CI/security gates and are not a comprehensive secret scan. Publication verified through PR #17, merge cf37e50. A later empty-index commit attempt demonstrated automatic hook invocation; prior manual full/negative runs validate checks. Original commit-time execution is not claimed.

## Repository navigation

- [`PROJECT_BLUEPRINT.md`](PROJECT_BLUEPRINT.md) — authoritative requirements, architecture and roadmap.
- [`PROJECT_PROGRESS.md`](PROJECT_PROGRESS.md) — verified phase progress, daily work and handover.
- [`ENGINEERING_GUIDE.md`](ENGINEERING_GUIDE.md) — concise explanations, commands and verification procedures.
- [`INTERVIEW_PREPARATION.md`](INTERVIEW_PREPARATION.md) — interview questions learned during each section.
- [`AGENTS.md`](AGENTS.md) — AI engineering workflow and project documentation policy.

As implementation grows, this README will link to `docs/architecture/`, `docs/security/`, `docs/runbooks/`, infrastructure code, deployment manifests and test evidence.

## Development and contribution workflow

1. Read the blueprint and current progress before beginning a task.
2. Work on a purpose-based branch from the approved base: `feature/pNN-description` for implementation, `fix/pNN-description` for corrections, `docs/pNN-description` for documentation/design, or `chore/pNN-description` for maintenance.
3. Implement and validate one milestone at a time; capture evidence.
4. Update relevant documentation and check for exposed secrets.
5. Review, commit and push the branch; open a PR to protected `main` when configured.
6. Merge only after required checks and review; record the checkpoint in `PROJECT_PROGRESS.md`.

## Security and cost notes

- Synthetic data only; no real customer records, financial transactions or credentials.
- Never commit `.env`, cloud keys, private keys, Terraform state or secrets.
- Cloud deployments require an explicit cost estimate, approval and teardown plan.
- Do not interpret a planned security control as implemented until its validation evidence is available.

## Evidence and demos

[PR #2: documentation baseline](https://github.com/Kashmitha/secure-cloud-platform/pull/2) is merged; baseline commit 1ac55f2, merge commit c3c2474. This is documentation/Git workflow evidence only.

[PR #3: Phase 00 checkpoint evidence](https://github.com/Kashmitha/secure-cloud-platform/pull/3) is merged; reviewed head f929c74, merge commit 2cb63f9. Local main synchronization and learner WSL editor confirmation complete the baseline milestone. No application deployment or CI implementation is implied.

Application demonstrations, successful pipeline runs, policy-denial evidence, dashboards, and recovery results will be added **after verification**. None is claimed by the documentation baseline.

## Learning outcomes

The project is intended to demonstrate cloud architecture, Infrastructure as Code, secure CI/CD, Kubernetes operations, GitOps, cloud identity, software supply-chain security, observability, resilience, cost awareness and practical troubleshooting.

---

*Maintained incrementally as an engineering portfolio. Documentation reflects verified work rather than marketing claims.*
