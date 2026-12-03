# SecureCloud Enterprise — Engineering Learning Guide

> **Purpose:** Your concise, cumulative practical handbook. After every completed section, add a small entry explaining **what the technology does, why it is needed, where configured, how to use it, how to verify it and how to troubleshoot it**. This is not a replacement for the blueprint or full external documentation.
>
> **Status:** Phase 00 completed and published through PRs #2/#3 on 2026-10-26; local main synchronized at 2cb63f9. Phase 01.1 completed through merged PR #4 and main synchronization on 2026-10-27; Phase 01.2 completed through merged PR #5 and main synchronization; Phase 01.3 completed through merged PR #6 and main synchronization on 2026-10-28; Phase 01.4 completed through merged PR #7 and main synchronization on 2026-10-31; Phase 01.5 completed through merged PR #8 and main synchronization on 2026-10-31; Phase 01.6 completed through merged PR #9 and main synchronization on 2026-10-31; Phase 01.7 completed through locally verified PR #10 merge and main synchronization on 2026-11-02; Phase 01.8 completed through locally verified PR #11 merge and main synchronization on 2026-11-02; Phase 01.9 completed through locally verified PR #12 merge and main synchronization on 2026-11-02; Phase 01 consolidated design approved and published through PR #13, merge a3ad424 verified 2026-11-12. Phase 02 practical scripting is next. No application implementation yet.

## How to use this guide

- Read the **current phase** in `PROJECT_PROGRESS.md`.
- Read the corresponding entry below before performing the task.
- Add exact commands **only after testing them** in the real WSL/project environment; label illustrative commands as examples.
- Keep one short entry per completed section; move extensive explanations into `docs/` and link to them.
- Record real failures and their root causes, not generic error lists.
- Never store secrets, private tokens or production identifiers.

## Phase map — what and why

| Phase | Main tools | What you learn / why it matters | Current guide state |
|---|---|---|---|
| 00 | WSL2, VS Code, Git | Reproducible Linux workspace and trustworthy project baseline | Complete; PRs #2/#3 and merge 2cb63f9 |
| 01 | Architecture, threat modeling | Define requirements and trust boundaries before building | Complete; consolidated design approved, PR #13 merge a3ad424 locally verified |
| 02 | Linux, Bash, Python, Git, pre-commit | Automate and validate developer work locally | Pending |
| 03 | NestJS/Spring Boot, PostgreSQL, Redis | Build a realistic workload for the platform | Pending |
| 04 | Docker, BuildKit | Package the workload consistently and securely | Pending |
| 05 | Terraform, Ansible, AWS VPC/EC2/IAM/S3 | Reproduce and manage infrastructure safely | Pending |
| 06 | Kubernetes, kind/k3d | Schedule, expose and troubleshoot workloads | Pending |
| 07 | Helm | Reusable Kubernetes application packaging | Pending |
| 08 | GitHub Actions, Jenkins | Automate quality/security checks and compare CI models | Pending |
| 09 | AWS ECR, EKS, IAM | Managed Kubernetes, cloud registry and identity | Pending |
| 10 | Argo CD, GitOps | Reconcile deployments from Git and support rollback | Pending |
| 11 | Load Balancer Controller, Ingress/Gateway API | Expose services securely with routing/TLS | Pending |
| 12 | Keycloak, OIDC, Secrets Manager, ESO | Authenticate users and manage sensitive configuration | Pending |
| 13 | Semgrep, Trivy, Checkov, Gitleaks, Kyverno/Gatekeeper | Detect defects and enforce policy before deployment | Pending |
| 14 | Syft, Cosign, SBOM | Inventory dependencies and verify artifact integrity | Pending |
| 15 | Prometheus, Grafana, Loki, OpenTelemetry | Observe metrics, logs and traces to diagnose problems | Pending |
| 16 | HPA, PDB, backup/restore | Operate under load and recover from failures | Pending |
| 17 | Runbooks, evidence, portfolio | Prove the complete platform works and can be explained | Pending |

## Phase 00 — Workspace and Git baseline

**What:** WSL2 Ubuntu is a Linux development environment on Windows; VS Code provides the editor; Git records and compares project changes. **Why:** Linux-based containers and Kubernetes tooling behave most predictably when the active repository and CLI tools are in Linux. **Where:** The authoritative repo should be under `/home/<linux-user>/...`, not a second independently edited Windows copy.

**Initial read-only verification (illustrative; safe to run):**

```bash
pwd
realpath .
uname -a
git --version
git status --short --branch
git remote -v
git log -5 --oneline
```

**Expected:** Linux path and correct Git repository; do not assume remote or commits exist. **If Git fails:** Check whether `.git` exists, whether the folder is the right repository, and whether the current branch is initialized. Do not run `git init` inside an existing repo blindly.

**Security check:** Inspect `.gitignore` and staged changes before committing; do not print secret values in shared logs.

**Further reading:** https://learn.microsoft.com/windows/wsl/ ; https://git-scm.com/docs ; https://code.visualstudio.com/docs/remote/wsl

**Checkpoint:** Actual workspace/Git state documented; feature branch/PR plan reviewed; initial docs adopted without overwriting prior work.

## Standard entry template — append once a section is verified

```markdown
### Phase NN, Section NN.N — Topic (COMPLETED YYYY-MM-DD)
- **What:** One- or two-sentence explanation.
- **Why / enterprise use:** Which concrete problem it solves.
- **Alternatives:** Why this tool was chosen.
- **Where configured:** Exact repo paths, relevant resources and config names (no secrets).
- **How to use:** Minimal, verified commands and key options.
- **How to verify:** Actual checks, expected results and evidence link.
- **Common failure / fix:** Real error, cause, fix and re-test.
- **Security and cost:** Relevant controls and cleanup.
- **Official docs:** Current canonical URL.
- **Git checkpoint:** Branch, commit and PR when known.
```

## Quick rules to remember

1. Terraform **plan** is not a deployment; inspect before `apply` and plan a `destroy` for labs.
2. Kubernetes **readiness** controls traffic eligibility; **liveness** determines restart behavior.
3. GitOps desired state is in Git; avoid untracked manual cluster changes.
4. OIDC authentication proves identity; authorization still needs role and resource checks.
5. An SBOM lists components; scanning and signature verification are separate controls.
6. A successful backup is not proven recoverable until a restore test succeeds.
7. Logs, metrics and traces answer different operational questions; correlate them carefully.
8. Document evidence, not assumptions, and keep the public README truthful.

## Phase 00.1 — Workspace observations (historical sequence, 2026-10-26)

- **What/why:** Linux Git and the editor must operate on one authoritative WSL repository; the remote selects the dedicated GitHub destination.
- **Where:** /home/devops_kashmitha/devsecops-mastery/01-secure-cloud-platform; Linux Git /usr/bin/git; branch codex/p00-project-realignment at b1186ac.
- **Verified commands:** pwd and command -v git returned those paths. git status --short --branch showed the expected documentation migration; git log -1 --oneline showed b1186ac; git diff --check produced no output and exited successfully; git diff --cached --stat showed an empty staging area before this checkpoint.
- **Learner-provided evidence:** git remote -v points to git@github.com:Kashmitha/secure-cloud-platform.git for fetch and push. This confirms the configured destination, not successful authentication or publication.
- **Staging concept:** git add selects content for the next commit, including deliberate deletions. git diff --cached reviews that exact selected snapshot. A plain unstaged diff does not include new untracked documents; review them after explicit staging.
- **Security:** a bounded check of current documents found no private-key headers, AWS access-key IDs, or recognized GitHub token patterns. Gitleaks/history scanning has not run; do not describe this limited check as comprehensive.
- **Troubleshooting:** if the branch/path differs, stop and inspect rather than running git init, resetting, or deleting files. A missing/new/deleted status can be expected during this approved documentation migration.
- **Current evidence:** baseline staged and checked; committed as 1ac55f2; pushed over SSH; PR #2 merged as c3c2474; local main synchronized; progress notes restored on codex/p00-checkpoint-record. The original observations above are historical, not the latest branch state.
- **Editor evidence:** learner explicitly confirmed the lower-left VS Code indicator shows WSL: Ubuntu on 2026-10-26. This is user-provided UI evidence, not an assistant-observed screenshot.
- **Closure:** [PR #3](https://github.com/Kashmitha/secure-cloud-platform/pull/3) published these records and merged as 2cb63f9; learner synchronized local main. Phase 00 complete on 2026-10-26.

## Phase 00 — Git baseline workflow demonstrated (2026-10-26)

- **What:** staging selects content; a commit records it locally; push publishes commits; a PR reviews/integrates a branch; pull updates the local branch afterward.
- **Why:** separate reviewable changes from the main baseline, retain evidence, and avoid losing uncommitted documentation while synchronizing.
- **Project evidence:** commit 1ac55f2; [merged PR #2](https://github.com/Kashmitha/secure-cloud-platform/pull/2); merge c3c2474; current records branch codex/p00-checkpoint-record based on that merge.
- **Verified learner commands:** git diff --cached --check passed; git commit and push -u origin codex/p00-project-realignment succeeded; git status/log verified synchronized main at c3c2474. A named path-specific stash preserved PROJECT_PROGRESS.md; restored working-tree status on the new branch shows only that file modified before these notes were added.
- **Command meanings:** --cached reads the staging area. push -u establishes upstream tracking. pull --ff-only updates without creating a merge commit and refuses diverged history. stash apply restores saved edits and retains the stash; pop also removes it on successful restoration.
- **Safe recovery:** stash only the intended tracked file; inspect stash list and working-tree changes; retain the backup until restoration and commit are verified. Stop on conflicts; do not force-reset or discard notes. Sensitive values must not be treated as safe merely because they are in a local stash.
- **Observed process issue:** baseline merged before the requested review pause. No rollback needed for the inspected docs; future PRs must wait for review. No formal GitHub approval/check status was claimed.
- **Security scope:** only documentation exists. Bounded credential-pattern checks found no matches; no comprehensive history scan or application security test has run. No AWS resources were created.
- **References:** https://git-scm.com/docs/git-add ; https://git-scm.com/docs/git-stash ; https://git-scm.com/docs/git-pull
- **Section gate satisfied:** checkpoint record f929c74 reviewed here, merged via PR #3 as 2cb63f9, and synchronized locally; WSL editor confirmed. Phase 00 complete. No automated CI pass or formal GitHub approval is claimed.

## Phase 01.1 — Business goal, actors, and protected assets (COMPLETED 2026-10-27)

### Objective and prerequisites

Understand the small financial-services simulation before deciding detailed permissions, network boundaries or tools. Phase 00 is complete; no new installation is required. The learner created docs/p01-business-architecture from verified main 2cb63f9; branch and HEAD verified on 2026-10-26. The docs/ prefix identifies documentation/design work; p01 identifies the phase. Future implementation uses feature/, fixes use fix/, and maintenance uses chore/. At branch creation the six prepared Markdown edits carried across with nothing staged. This is historical setup evidence.

### What and why

A business requirement describes a needed capability. A functional requirement states what the system does; a non-functional requirement states a quality or constraint such as confidentiality, availability, or bounded response time. Naming actors and assets first makes later authorization and failure tests specific instead of relying on installing security tools.

We are modeling a fictional provider with customer login, synthetic accounts, simulated transfers, mock notifications, audit events, and restricted administration. Thousands of customers is a design scenario, not tested capacity. No real money, customer PII, or production credentials.

### Proposed actors and role separation

| Actor | Intended responsibility | Boundary to preserve |
|---|---|---|
| Customer | Use permitted features on their own synthetic accounts | Cannot read or change another customer's private records |
| Application administrator | Perform specifically authorized business administration | No blanket right to rewrite transaction history or bypass audit |
| Platform engineer/operator | Deploy, observe, maintain, and recover services | Deployment permission does not automatically authorize business API actions; privileged database/cloud access must also be restricted and audited |

These are initial design roles for learner review, not implemented permissions. A platform administrator may possess powerful technical access; separating roles alone is not proof that business data is inaccessible to them.

### Clarification — deployment and business permissions (2026-10-27)

Deployment permission lets an engineer release an approved software version. Business permission lets an application identity perform a specific action on account data. Fixing a login bug needs the former; it does not justify giving the engineer an application role that can directly edit customer balances. These separate permissions reduce accidental changes and misuse if an identity is compromised.

An analogy: a mechanic may repair a taxi, but that does not grant permission to take money from its passenger. In this project, a customer may initiate an authorized simulated transfer through validation and audit rules; deploying the API does not itself grant that customer action. Synthetic balances still require integrity controls.

Deployment is powerful: malicious code could access data through the application's permissions. Role separation therefore also needs reviewed releases and restricted, audited database/cloud access. This is design guidance, not an implemented security guarantee.

Learning review passed on 2026-10-27: the learner explained the privacy risk of cross-customer access, then correctly identified that releasing a login bug fix needs deployment permission without balance-editing permission. The initial confusion was resolved with the repair analogy; this is a verbal design exercise, not an executed authorization test.

### Assets and architecture relevance

Protect synthetic account balances and transaction records against unauthorized change; identities and tokens against impersonation; audit evidence against tampering; configuration/credentials against exposure; service availability against outages. The API validates identity and authorizes actions before accessing PostgreSQL. Redis supports cache/async work and is not the durable source of financial transaction truth, per the blueprint.

Example functional requirement: an authenticated customer can retrieve their own account. Example security requirement: the API rejects unauthorized retrieval of another customer's account. Distinguishing login from permission is essential; a valid login alone does not authorize every record.

### Learner exercise and expected result

Branch creation is verified. Read this entry, then explain briefly:
1. Why should a logged-in customer still be denied another customer's private account data?
2. Why should deploying the API not automatically grant permission to alter account balances through it?

Discuss whether the proposed actors match the business scenario. The assistant maintains the Markdown; the learner reviews and explains the design. Do not write application code yet.

### Planned validation and failure scenario

- Positive: customer A reads their own synthetic account.
- Negative: customer A requests customer B's private account; no private data returned.
- Failure: database unavailable during a transfer; the platform must not falsely report a successful transfer. Transaction details and consistency rules are designed in later sections.

These are future acceptance scenarios, NOT EXECUTED tests. A review misconception to correct is assuming authentication, a UI-hidden control, or internal network placement replaces API authorization.

### Completion criteria and checkpoint

Learner branch exists; learner can distinguish actors, assets, authentication, and authorization; ownership and role separation are reviewed. Then document accepted scope/remaining questions and prepare one focused Phase 01.1 commit/PR, including the Phase 00 closeout notes. Later Phase 01 tasks define detailed requirements, trust boundaries, architecture decisions and risk register. Do not mark the whole phase complete after this introductory exercise.

### Official learning resources

- [OWASP threat modeling](https://community.owasp.org/Threat_Modeling)
- [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

**Phase 01.1 Git closure:** reviewed commit e92d71f published and merged via [PR #4](https://github.com/Kashmitha/secure-cloud-platform/pull/4) as 0389e9c; main synchronized and progress notes restored on docs/p01-acceptance-requirements. No implemented authorization controls or CI pass implied.

## Phase 01.2 — Acceptance requirements: own-account read (COMPLETED 2026-10-27)

- **Objective:** Turn one business capability into observable outcomes that can later become tests.
- **Concept / why:** A requirement states what must happen. An acceptance scenario gives a starting situation (Given), an action (When), and an observable result (Then). This makes a vague statement such as “accounts are secure” reviewable before writing code. Plain prose is sufficient; no new test framework or installation is needed.
- **Where:** This guide holds the small draft; progress records its review state. The blueprint remains the scope authority. Current branch: docs/p01-acceptance-requirements at 0389e9c.
- **Proposed capability AC-READ-01:** An authenticated customer can retrieve their own existing synthetic account information when the data dependency is available. Ownership must be checked by the API; a supplied account identifier is not proof of permission. This read operation must not change balances.

| Scenario | Given | When | Then (proposed acceptance outcome) |
|---|---|---|---|
| Success | Customer A is authenticated, owns the requested existing account, and the database is available | A requests that account | Return A's stored synthetic account information without changing it |
| Unauthorized access | A is authenticated but the requested account belongs to B | A requests B's private account | Deny access and return none of B's private account data |
| Dependency failure | A is authenticated and the database cannot supply the requested account | A requests their account | Return a controlled error; do not invent a balance, return success with zero, or disclose connection secrets |

These three rows are **design scenarios, NOT EXECUTED tests**. They are a first slice, not the full acceptance suite. Anonymous/expired sessions, absent accounts and exact endpoint/status-code behavior will be specified later. No stale-cache fallback is proposed here.

- **Small learner task:** Review the rows and explain what should happen when the database is unavailable and why a zero balance is misleading. The assistant writes the documentation; the learner reviews the behavior. No application commands yet.
- **Expected result:** Learner distinguishes a legitimate stored zero from missing/unavailable data and accepts or corrects the proposed outcomes.
- **Validation/security plan:** Later tests must verify returned ownership, no cross-customer data, no write during reads and controlled dependency failure. For now validate scenario clarity through learner review; do not record runtime PASS.
- **Troubleshooting drill:** A proposed response says “success, balance 0” during a database outage. Identify that unavailable data has been converted into false account information; require an explicit failure instead.
- **Completion criteria:** Learner reviews these outcomes, explains the failure case, and any corrections/open questions are documented. Then perform the reviewed documentation Git checkpoint. This does not complete Phase 01's overall architecture/threat-model deliverables.
- **GitHub checkpoint:** After review, inspect changed files and staged diff, run whitespace and bounded secret-exposure checks, then guide learner commit/push/PR. Include restored previous-section evidence; do not create a separate cleanup-only PR.
- **Reference:** [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) for enforcing resource permissions. The scenario identifiers and proposed outcomes above are this project's design draft.

**Learning review — 2026-10-27:** Learner correctly identified that database unavailability must not produce balance data. Clarification: the true stored balance may be zero or nonzero; neither can be inferred from a failed read. A controlled error preserves the distinction between unknown data and a valid zero. The learner's answer is conceptual evidence only; the three draft scenarios have not been run against an API. Section Git checkpoint completed through PR #5 as recorded below.

**Phase 01.2 Git closure:** reviewed commit 352b3b8 published and merged through [PR #5](https://github.com/Kashmitha/secure-cloud-platform/pull/5) as a0faee1. Main synchronized; latest AGENTS/progress notes restored on docs/p01-authentication-cases. The acceptance scenarios remain unimplemented and unexecuted.

## Phase 01.3 — Authentication acceptance cases: missing login (COMPLETED 2026-10-28)

- **Objective:** Specify the minimum identity condition for reading private account data.
- **Concept / why:** Authentication establishes who is requesting access; authorization decides what they may access. An account identifier selects a record, but does not prove the requester's identity. A hidden page or an unguessable-looking identifier cannot replace API checks.
- **Where / prerequisites:** This guide holds the draft. Branch docs/p01-authentication-cases starts at a0faee1; Phase 01.2 is complete. No new technology, setup, installation or application command is required for this design exercise.
- **Proposed requirement AC-AUTH-01:** The API must reject a request for private account information when the requester has no valid authentication. Return no private account data and do not disclose whether a supplied account identifier exists to the unauthenticated requester. The exact HTTP response contract remains to be specified.
- **Given / When / Then:** Given a requester has not logged in and supplies no valid authentication, when they request private account information using a known account identifier, then reject access without returning the account's private data. This is a proposed scenario, NOT an executed API test.
- **Small learner task / expected result:** Explain whether a requester who knows a valid account identifier may retrieve its private data without a valid login, and why. The learner reviews; the assistant writes the Markdown.
- **Validation/security plan:** Later send a direct API request without authentication, bypassing the browser UI, and check that the API denies access and returns no private data or existence signal. No runtime PASS is claimed now. Compare with the earlier positive own-account scenario, which requires both identity and ownership checks.
- **Troubleshooting drill:** The website redirects to login, but a direct API request still returns account data. That is incomplete protection: enforce authentication at the API, not only the website.
- **Completion criteria:** Learner reviews the proposed missing-login behavior and explains why account-ID knowledge is insufficient; corrections/open questions are recorded. Prepare the reviewed documentation checkpoint. Expired/invalid credentials and detailed response codes are follow-up cases, not silently completed here.
- **GitHub checkpoint:** After learning review, present explicit staging/checks, commit, push, PR creation and merge instructions together; learner executes and shares results for verification. Stop on unexpected changes, failures or unmet GitHub requirements. Include restored prior checkpoint evidence and the permanent workflow preference; no cleanup-only PR needed.
- **Reference:** [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html). These requirement identifiers are local design labels, not implemented endpoints.

**Learning review — 2026-10-28:** Learner correctly explained that exposing balance data to someone who only knows an account ID violates privacy and may assist fraud. Account-ID knowledge proves neither identity nor permission; valid authentication and resource authorization are still required. A balance alone is not proof of another person's identity. This confirms the introductory missing-login case conceptually, not through an executed API test. Expired/invalid credentials and exact response codes remain unfinished; this introductory section closes only the missing-login scenario.

**Phase 01.3 Git closure:** learner committed the five reviewed documents as 612c3d8, published the branch, merged [PR #6](https://github.com/Kashmitha/secure-cloud-platform/pull/6) as b81ccf0 and synchronized clean main. Remote/local diffs match and committed whitespace checks pass. No CI run or executed API security test claimed. The PR description was empty; future PRs should include the supplied change and validation summary. Next section covers credential validity after learner branch preparation.

## Phase 01.4 — Expired or invalid authentication proof (COMPLETED 2026-10-31)

- **Objective / why:** Recognize that a past login does not authorize requests indefinitely. The API must validate the authentication proof accompanying the current request, then apply ownership/role permissions. This limits reuse of stale or invalid credentials.
- **Where / prerequisites:** Documentation exercise on docs/p01-session-validity at b81ccf0. No installation or application command. Phase 03 will implement the app; Phase 12 integrates the full Keycloak/OIDC identity setup with evidence. These draft requirements do not claim that either exists now.
- **Draft requirement AC-AUTH-02:** Deny a private-account request if its sole authentication proof is expired or invalid. Do not return private account information. Knowing the account ID or having logged in earlier does not override failed validation.

| Proposed case | Starting situation and request | Expected outcome |
|---|---|---|
| Expired proof | Customer A owns the account, but the only authentication proof supplied with the request is expired | Deny this request without private account data |
| Invalid proof | Request supplies authentication proof that fails validation, for example because it was altered | Deny this request without private account data |

These are proposed acceptance scenarios, NOT EXECUTED tests. An approved refresh/sign-in flow may obtain fresh valid proof for a subsequent request; the API must not accept expired proof merely because such a flow exists. Exact credential format, response codes, refresh, revocation, time validation details and provider setup remain to be specified and verified later.

- **Small learner task / expected result:** Explain whether account ownership and a successful login yesterday permit an account read today when the request supplies only expired authentication proof. Distinguish ownership permission from current valid identity proof.
- **Validation/security plan:** Later compare a valid authenticated owner request with expired and invalid-proof requests; verify rejection and no private-data disclosure in negative cases. No runtime PASS now.
- **Troubleshooting drill:** The API accepts expired proof because it only remembers that the user once logged in. Require validation of the proof actually supplied to the protected endpoint; browser-only checks are insufficient.
- **Completion criteria:** Learner reviews both related cases and explains the expired-owner scenario; document corrections/open questions and complete the combined reviewed Git/PR checkpoint. This does not finish Phase 01 architecture or remaining business requirements.
- **GitHub checkpoint:** Group these related credential-validity cases in one section checkpoint. Present explicit add/checks/commit/push/PR/merge together after review; learner executes and shares results. Stop on errors or unmet repository requirements.
- **When coding begins:** Canonical Phase 02 includes Bash/Python and Linux/networking exercises. Phase 03 starts the NestJS/PostgreSQL/Redis application baseline. Remaining Phase 01 requirements, architecture/trust boundaries, ADRs, diagrams and threat/risk review must be completed first. Do not generate the entire app or skip the agreed learning sequence.
- **Reference:** [OWASP authentication guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html); consult current official Keycloak/OIDC documentation before implementation. No new technology setup is performed in this lesson.

**Learning review — 2026-10-31:** Learner correctly rejected returning balance/personal information for an expired-proof request and recognized the risk of reuse. A stolen expired proof is useful to an attacker only if the API fails to enforce expiry; a correct API rejects it even when it names the account owner. The expiry case and invalid-proof denial remain proposed acceptance requirements, not executed API tests. Refresh/sign-in, credential format and exact response contract remain implementation decisions. The introductory section checkpoint is complete as recorded below.

**Phase 01.4 Git closure:** learner committed four reviewed documents as f781b79, published the branch, merged [PR #7](https://github.com/Kashmitha/secure-cloud-platform/pull/7) as 23607a2 and synchronized clean main. Remote/local diffs match; committed whitespace and bounded credential-pattern checks pass. No CI run, implemented auth control or executed API test claimed. Next: simulated-transfer acceptance requirements after learner branch preparation.

## Phase 01.5 — Simulated-transfer requirements: atomic balance changes (COMPLETED 2026-10-31)

- **Objective / concept:** Specify that a simulated transfer's debit (subtract from sender) and credit (add to recipient) succeed together. Atomicity means the database operation takes effect as a whole or has no effect. It prevents a stored half-transfer that loses or creates synthetic funds.
- **Where / prerequisites:** Draft on docs/p01-transfer-requirements at 23607a2. Use synthetic account balances and integer demo units. This exercise assumes no fees or concurrent operations; it is not a full currency/data model decision. No application commands, SQL execution or installation yet.
- **How it fits:** An authenticated customer may initiate a permitted transfer from their own source account to a valid recipient through business validation. That does not grant direct arbitrary balance-editing permission. PostgreSQL is the durable system of record; Redis is not a substitute for the committed transfer record.
- **Proposed requirement AC-TRANSFER-01:** For a permitted transfer between two existing distinct synthetic accounts, commit the debit and credit together. A failure preventing completion before commit must leave neither balance change committed and must not be reported as success. A completed transfer record must agree with the committed balance changes; audit/retry details are follow-up work.

| Case | Given / When | Required final stored result |
|---|---|---|
| Success | A has 100, B has 40; permitted transfer of 25 from A to B completes and commits | A=75, B=65; report one completed transfer |
| Failure before commit | Same starting balances; a failure between the tentative debit and credit prevents completion before commit | A=100, B=40; no completed transfer or success response |

Both starting and successful totals equal 140. A=75/B=40 after failure would be a stored half-transfer and violate the requirement. These are proposed acceptance scenarios, NOT EXECUTED database/API tests. The failure case is explicitly before commit; if commit succeeds but the response is lost, the client cannot infer rollback. That retry/unknown-outcome case is separate follow-up work.

- **Technology preview / alternatives:** A PostgreSQL database transaction will later group these related writes. Independent committed updates followed by an ad hoc refund are not an equivalent guarantee; the refund could also fail. SQL transaction commands, application-library behavior, setup, verification and failure injection belong to the Phase 03 hands-on implementation; no executable commands are prescribed here.
- **Small learner task:** Starting from A=100/B=40, the tentative debit runs but the credit fails before commit. State the final stored balances and explain why leaving A at 75 would be incorrect. No Markdown authoring or code is required from the learner for this review.
- **Expected result / completion criteria:** Learner identifies that neither balance change may remain committed, explains the missing-funds risk and reviews/corrects this first acceptance slice. Further validation, insufficient funds, concurrent transfers, audit persistence and idempotent retries remain unfinished requirements; this slice alone does not finish financial requirements or Phase 01.
- **Validation/security plan:** Later test both successful commit and controlled failure before commit, inspect stored balances and transfer status, and verify authentication/source ownership. No runtime PASS now. Keep sensitive details out of error responses and use only synthetic data.
- **Troubleshooting drill:** A failure test leaves A=75/B=40. Suspect independently committed updates or a write outside the intended transaction; inspect the transaction boundary during implementation rather than disabling the test.
- **GitHub checkpoint:** After learning review, validate the documentation diff, whitespace and bounded credential exposure, then provide explicit staging/commit/push/PR/merge together. Learner executes and shares results for verification; include previous-section closeout records in that normal checkpoint.
- **Official reading:** [PostgreSQL transaction tutorial](https://www.postgresql.org/docs/current/tutorial-transactions.html), checked 2026-10-31. This lesson introduces a requirement; it does not claim a database is running or transaction code exists.

**Learning review — 2026-10-31:** Learner initially treated the tentative deduction as permanently saved and described A=75/B=40 after failure. Clarified that commit saves the whole operation and rollback cancels its tentative changes; this is not an independently committed deduction followed by a refund. Rechecks passed: successful commit A=75/B=65, and failure before commit A=100/B=40. These are verbal acceptance-scenario checks, not executed SQL/API tests. Follow-up transfer-validation/retry/concurrency requirements remain pending; this introductory section publication is complete as recorded below.

**Phase 01.5 Git closure:** learner committed four reviewed documents as 415e537, published the branch, merged [PR #8](https://github.com/Kashmitha/secure-cloud-platform/pull/8) as 3766713 and synchronized clean main. Remote/local diffs match; committed whitespace and bounded credential-pattern checks pass. No CI or runtime database/API tests claimed. Learner reports deleting the merged branch; its local counterpart still exists and does not affect continuation. Next: amount/insufficient-funds validation after learner branch preparation.

## Phase 01.6 — Transfer amount and insufficient-funds validation (INTRODUCTORY SECTION COMPLETED 2026-10-31)

- **Objective / why:** Reject an invalid simulated transfer before it can change account balances. Atomicity protects grouped changes; validation decides whether the operation should happen at all. Both are needed.
- **Where / prerequisites:** Draft on docs/p01-transfer-validation at 3766713. No new tool, installation or programming command. Examples use integer synthetic units, no fees/concurrent activity, existing distinct accounts and valid authentication/source permission; these assumptions are not a full currency-model decision.
- **Proposed requirement AC-TRANSFER-02:** A transfer amount must be greater than zero and must not exceed the source's available balance. This is a proposed no-overdraft rule for learner review. Reject an invalid amount or insufficient funds without changing either balance or recording a completed transfer. The API must enforce it even if the request bypasses browser controls.

Starting balances for each independent scenario: **A=50, B=20**.

| Requested amount from A to B | Proposed outcome | Final stored balances |
|---|---|---|
| 25 | Valid in this controlled example; success only after atomic commit | A=25, B=45 |
| 0 | Reject: amount must be positive | A=50, B=20 |
| -10 | Reject: negative amount is not a valid transfer | A=50, B=20 |
| 80 | Reject: insufficient source funds | A=50, B=20 |

A request equal to the available balance can leave A at zero under this proposed no-fee rule, assuming all other checks pass. Do not silently introduce overdraft, partial-transfer or fee behavior. These are proposed acceptance scenarios, NOT EXECUTED API/database tests.

- **Small learner task:** For amounts 80 and -10, state whether the API should accept or reject, the final balances and why. The assistant writes Markdown; the learner reviews the rules. No code required for this exercise.
- **Expected result / completion criteria:** Learner distinguishes invalid amount from insufficient funds and explains that neither rejected request changes balances. Accept/correct the draft rule, record open questions, then complete the normal combined Git checkpoint. This does not complete all transfer/business requirements or Phase 01.
- **Validation/security plan:** Later test positive, zero, negative, exact-balance and excessive amounts, inspect persisted balances/transfer status and send direct API requests bypassing UI checks. Check malformed/non-numeric input too when the request schema is defined. No runtime PASS claimed now.
- **Troubleshooting drill:** Subtracting -10 would mathematically add 10 to A, while crediting -10 would remove 10 from B. Reject the input rather than relying on the balance-update arithmetic to make it safe. Test rejection at the API boundary during implementation.
- **Implementation questions left open:** Currency representation/precision and upper bounds, request schema/error codes, concurrent spend protection and audit/retry behavior. A browser or stale balance check alone cannot guarantee correctness under concurrency; database enforcement will be designed and tested later.
- **GitHub checkpoint:** After review, validate documentation/whitespace/bounded credential exposure and provide explicit add/checks/commit/push/PR/merge in one message. Learner executes and shares results; include prior closeout evidence in that section checkpoint.
- **Reference:** The blueprint's simulated-transactions scope and [PostgreSQL transaction tutorial](https://www.postgresql.org/docs/current/tutorial-transactions.html) for grouping writes. The positive-amount/no-overdraft policy here is a proposed project business rule, not a claim that database transactions automatically enforce it.

**Learning review — 2026-10-31:** Learner correctly rejected 80 because the source holds only 50, and rejected -10 as a negative transfer amount. Learner answered 0 transfers for the remaining-state question; clarified that zero operations complete, while both stored balances remain A=50/B=20. This is conceptual review with a mentor-supplied balance clarification, not an executed validation test or proof of broader mastery. The introductory section Git checkpoint is complete as recorded below; detailed amount representation and concurrency/retry requirements remain open.

**Phase 01.6 Git closure:** learner committed four reviewed documents as d7e3011, published the branch, merged [PR #9](https://github.com/Kashmitha/secure-cloud-platform/pull/9) as 14297c6 and synchronized clean main. Remote/local diffs match; committed whitespace and bounded credential-pattern checks pass. No CI or runtime database/API tests claimed. Next: transfer retries/idempotency after learner branch preparation; retain the original learning clarification without assuming broader mastery.

## Phase 01.7 — Transfer retries and idempotency (INTRODUCTORY SECTION COMPLETED 2026-11-02)

- **Objective / why:** Prevent a customer retry from applying an already completed simulated transfer again. A network timeout or lost response leaves the client uncertain; it does not prove the database failed or rolled back.
- **Concept:** Idempotency means repeating the same logical request has no additional business effect. A client-supplied request key identifies the intended operation. Reuse it for a retry of that same operation; a new intended transfer needs a new key. The key is not a password or proof of identity and does not replace authentication/authorization.
- **Where / prerequisites:** Draft on docs/p01-transfer-retries at 14297c6; synthetic data only. No new tool, install or application command. Implementation belongs to the later application phase.
- **Proposed requirement AC-TRANSFER-03:** For the same authenticated customer, same request key and same transfer details, an authorized retry of a completed transfer returns its existing result without another debit/credit or completed-transfer record. Reusing that key with changed source, recipient or amount must be rejected without another transfer. Identity/permissions must still be validated for each request; do not reveal another customer's stored result.

Example: **A=100, B=40; permitted transfer of 25**, with illustrative request key `demo-transfer-001`.

| Event | Stored balances | Completed transfers for this logical request |
|---|---|---:|
| First request commits, but its response is lost | A=75, B=65 | 1 |
| Customer retries the identical request using the same key | A=75, B=65 | 1 |
| Incorrect duplicate processing to prevent | A=50, B=90 | 2 |

These are proposed acceptance scenarios, NOT EXECUTED API/database tests. A response loss after commit differs from a confirmed failure preventing commit: do not assume rollback or issue another transfer merely because the caller saw a timeout.

- **Design considerations / alternatives:** The request identity/result and transfer effects need consistent durable recording so a crash cannot leave a committed transfer with no duplicate-detection record. PostgreSQL remains the system of record; a Redis cache alone is not a durable correctness guarantee. Guessing duplicates only from equal amounts/recipients is inadequate because a customer may intentionally request two identical transfers. Exact persistence/constraint design and response handling are not implemented or approved here.
- **Scope limits / open questions:** Define the key's retention/replay window, concurrent same-key/in-progress behavior, missing-key/error handling and status lookup before implementation. The numeric exercise assumes a retained completed record. Do not claim unlimited replay protection, automatic exactly-once execution, or successful processing of every retry. No retry policy for all errors is prescribed.
- **Small learner task:** Starting at A=100/B=40, transfer25 commits but its response is lost. An identical authorized request then arrives with the same request key. State final balances and completed-transfer count, and explain why no second deduction is allowed.
- **Expected result / completion criteria:** Learner distinguishes lost response from confirmed rollback and recognizes reuse of the existing result rather than another balance change. Review/correct this acceptance slice, record open questions and complete the combined Git checkpoint. This does not complete concurrency requirements or Phase 01.
- **Validation/security plan:** Later test first commit plus dropped response, identical same-key retry, changed-payload rejection and concurrent duplicates; inspect durable balances and transfer records. Also verify unauthorized callers cannot retrieve stored results. No runtime PASS now.
- **Troubleshooting drill:** A retry leaves A=50/B=90. Check whether the client generated a new key for the retry or whether the server failed to enforce duplicate protection. Do not disable retries or claim a UI-only solution is sufficient.
- **GitHub checkpoint:** After learner review, validate documentation/whitespace/bounded credential exposure and provide explicit add/checks/commit/push/PR/merge together. Learner executes; verify actual outputs and PR afterward. Include prior closeout records in the normal checkpoint.
- **Official reading:** [AWS Builders Library: Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/), checked 2026-10-31. Reading this design reference does not provision AWS or alter the local-first plan.

**Learning review — 2026-11-02:** Learner correctly supplied A=75/B=65 and one completed transfer after the same-key retry, rather than a second transfer or rollback. Mentor reinforced returning the existing result without additional balance changes. This is conceptual evidence for the introductory lost-response scenario, not executed API/database tests. The example assumes the completed record is retained and the retry has the same authorized caller and details; retention, concurrency and implementation remain open. This introductory checkpoint is closed as recorded below.

**Phase 01.7 Git closure:** local history verifies reviewed four-document commit 68c5d40 merged via PR #10 as 4499352 and clean main matching origin/main. Committed diff reviewed and whitespace check passed. GitHub connector unavailable: no live PR metadata, formal review or CI check queried this turn. No API/database tests claimed. Next: concurrent-transfer requirements after learner branch preparation.

## Phase 01.8 — Concurrent transfers competing for funds (INTRODUCTORY SECTION COMPLETED 2026-11-02)

- **Objective / why:** Preserve the no-overdraft rule when different requests overlap. Concurrency means operations are in progress at the same time; both may read the same old balance before either finishes. That observation alone does not make both spends valid.
- **Where / prerequisites:** Documentation exercise on docs/p01-concurrent-transfers at 4499352. Learner corrected the po1/p01 branch typo without losing work. No new software, installation or executable application commands.
- **Concept distinction:** Atomicity protects the debit/credit inside one transfer. Idempotency prevents repeating one logical transfer. Concurrency protection coordinates different transfers that share account state. Two different request keys do not bypass the available-funds rule.
- **Proposed AC-TRANSFER-04:** Concurrent distinct transfers must not together spend more than the source's available funds. Each committed transfer must satisfy the funds rule under the concurrency-control design, with its debit/credit recorded atomically. A rejected/aborted request must not leave balance changes or be reported as completed. The winner need not be chosen in advance.

Controlled scenario: **A=100, B=0, C=0**, no fees, deposits or other activity. Two valid authorized requests with different keys overlap: A sends 80 to B and A sends 80 to C.

| Event / outcome | Required stored result |
|---|---|
| Both requests initially observe A=100 | Do not treat two stale observations as approval for spending 160 |
| Transfer to B commits first | A=20, B=80, C=0 |
| Transfer to C then resolves against the remaining funds | It cannot commit an 80-unit spend; A=20, B=80, C=0; one completed transfer |
| Transfer to C wins instead | Symmetric permitted result: A=20, B=0, C=80; one completed transfer |

These are proposed acceptance scenarios, NOT EXECUTED tests. The exercise assumes one request commits successfully. Other operational failures could leave neither completed; if the first rolls back instead of committing, funds may remain available to the second. Both transfers completing is not permitted with only the starting 100 and no other activity.

- **Implementation preview / alternatives:** Later compare a database lock plus a funds check, a guarded balance update with its result checked, and stronger transaction isolation with appropriate retries. None is selected or implemented here. Plain transaction boundaries alone or a browser/application pre-read check are not proof of correct concurrent behavior. PostgreSQL remains the durable source of truth; an in-process lock alone would not coordinate multiple application replicas.
- **Small learner task / expected result:** After the first 80-unit transfer commits from A=100, can the second distinct 80-unit transfer also commit, and what should A's balance remain? Explain the insufficient-funds reason.
- **Validation/security plan:** Later coordinate overlapping API/database requests, inspect balances and completed-transfer records, check funds conservation/no overdraft, and verify every request's authentication/source permission. Include both potential winners and controlled failures. No runtime PASS claimed now.
- **Troubleshooting drill:** Both calls check 100 and return success. Suspect a race between checking funds and applying the write; inspect the database enforcement and transaction/isolation behavior, not just the UI's disabled button.
- **Completion criteria / Git checkpoint:** Learner reviews the constrained two-request outcome and distinguishes separate requests from retries. Record open implementation questions, validate the documents and present the full learner-run staging/checks/commit/push/PR/merge sequence together. This does not finish Phase 01 architecture or all transfer requirements.
- **Official reading:** [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html), checked 2026-11-02. Consult the chosen database/library version again before implementing a locking/isolation strategy.

**Learning review — 2026-11-02:** Learner correctly rejected the second 80-unit transfer and supplied remaining A=20 after the first commits from 100. Mentor reiterated that only 20 is available and one transfer completes under the controlled assumptions. This is conceptual outcome review, not an executed concurrency test or a selected database locking/isolation strategy. Implementation remains pending; the introductory section Git checkpoint is closed as recorded below.

**Phase 01.8 Git closure:** local history verifies prepared four-document commit 6f33270 merged through PR #11 as bf8c932, with clean main matching origin/main. Committed whitespace and bounded credential-pattern checks pass. Live GitHub metadata/reviews/CI not queried; no runtime API/database tests claimed. Next: audit/mock-notification requirements after learner branch preparation.

## Phase 01.9 — Audit evidence and mock-notification failure (INTRODUCTORY SECTION COMPLETED 2026-11-02)

- **Objective / why:** Distinguish the authoritative record of a completed transfer from the message informing the customer. Delivery failure must not cause a second transfer or erase the history of the first.
- **Where / prerequisites:** Documentation exercise on docs/p01-audit-notifications at bf8c932; synthetic accounts and mock delivery only. No new technology setup, scripts or real messages to customers.
- **Concept:** Audit evidence records who performed an action, what happened and when. A notification reports an event to a recipient. A delivered message is not the financial system of record; a failed message does not prove a committed transfer failed. PostgreSQL remains the durable source of truth under the blueprint.
- **Proposed AC-AUDIT-01:** A completed transfer must have durable, consistent evidence linking synthetic actor ID, action/outcome, transfer ID, timestamp and correlation ID. Preserve that evidence when notification delivery fails. Exclude secrets, authentication tokens and real PII. Append-only behavior, access control, retention and consistent record persistence need a reviewed implementation; a log line alone does not establish those guarantees.
- **Proposed AC-NOTIFY-01:** Handle mock notification delivery separately from the committed transfer outcome. If delivery fails after commit, record/retain delivery failure or pending status and make notification work recoverable for retry. Do not repeat debit/credit or claim the message was delivered. A notification retry must refer to the existing transfer, rather than submit another transfer.

Controlled example: A=100/B=40, permitted transfer25 commits with durable transfer/audit evidence; only the later mock delivery fails.

| State | Required outcome |
|---|---|
| Transfer committed | A=75/B=65; one completed transfer and its durable evidence |
| Mock notification fails afterward | Balances and completed transfer remain unchanged; delivery is pending/failed, not delivered |
| Notification work is retried | Attempt delivery for the existing transfer; no new debit/credit or completed-transfer record |

These are proposed requirements, NOT EXECUTED API/database/delivery tests. This scenario assumes durable commit/evidence already succeeded; it does not excuse losing audit evidence during a crash. A business reversal would be a separate authorized operation, not automatic rollback of an already committed transfer because its message failed.

- **Design questions / alternatives:** Reliable handoff from durable commit to asynchronous work, deduplication, retry limits/backoff and terminal-failure handling must be specified and tested later. A durable pending-event record with asynchronous dispatch is one option to evaluate; no pattern/library is selected here. Redis queue/pub-sub alone is not proof of crash-safe delivery; do not claim exactly-once notification delivery.
- **Small learner task / expected result:** State A/B balances after the notification fails and explain whether we should repeat the transfer or retry only notification work. Distinguish completed transfer from delivery status.
- **Validation/security plan:** Later inject delivery failure after commit, inspect balances/transfer/audit evidence, recover notification work and verify no extra transfer. Review redaction and authorized access to audit records. No runtime PASS now.
- **Troubleshooting drill:** A notification retry creates a second debit. Trace whether the retry calls the transfer operation instead of delivery for its existing transfer ID; enforce separation in the implementation and tests.
- **Completion criteria / checkpoint:** Learner reviews the committed-transfer/delivery-failure outcome and the purpose of durable evidence. Record open persistence/security questions, validate docs and provide the full learner-run add/checks/commit/push/PR/merge workflow together. This does not complete Phase 01 architecture or all audit/recovery design.
- **Project reference:** PROJECT_BLUEPRINT.md section 3 specifies simulated transactions, audit and asynchronous mock notifications. This draft elaborates those proposed behaviors without claiming runtime implementation or approving a detailed persistence architecture.

**Learning review — 2026-11-02:** Learner correctly supplied A=75/B=65 and chose retrying only notification delivery, without repeating the committed transfer. Retain the existing transfer/audit evidence and delivery's pending/failed status; retry delivery for the existing transfer ID. This is introductory scenario review, not an executed delivery/recovery test or demonstrated audit-control implementation. Persistence consistency, retention/access/redaction controls and retry/deduplication mechanics still require design/testing. Introductory section Git closure is recorded below.

**Phase 01.9 Git closure:** local history verifies prepared four-document commit 803832b merged through PR #12 as 5acf3b7, with clean main matching origin/main. Committed whitespace and bounded credential-pattern checks pass. Live GitHub metadata/reviews/CI not queried; no runtime API/database/delivery tests claimed. Next: administration/health requirements after learner branch preparation.

## Phase 01 consolidated design review — remaining requirements, architecture and threats

**Design v1.0 — learner approved 2026-11-12; drafted 2026-11-02. Status: ACCEPTED DESIGN / PUBLISHED THROUGH PR #13; not implemented.** The learner approved this consolidated package, including P01-ADR-001 through P01-ADR-006 and the documented defaults/implementation-entry limits. PROJECT_BLUEPRINT.md v1.1.0 records the authoritative accepted summary. Proposal wording below preserves the reviewed draft; it no longer denotes pending design approval. Runtime tests remain NOT RUN and risks OPEN. Published as f8e3f3c through PR #13, merge a3ad424; clean synchronized main verified 2026-11-12.

### Review objective and reading order

Understand what we will build, which identities may act, where data crosses a trust boundary, and how failures/security controls will later be tested. Read the permissions and architecture first, then proposed decisions and the risk register. The learner reviews one cohesive design; the assistant authors documentation. A short overall explanation or requested correction is sufficient; no separate quiz/PR for each row.

### A. Proposed application boundary and permissions

Business goal: demonstrate frequent, traceable, secure releases of a fictional financial API, not build a real bank. Use synthetic identities, fixed seeded demo accounts and simulated transfers. Phase 03 starts with the smallest working slice; it does not implement every platform tool at once. Keycloak registration/login is the eventual identity flow; no real email, real payments or customer PII.

Default-deny applies to business endpoints. Permissions are checked by the API against validated identity and ownership, not trusted request fields or hidden UI buttons. Customer A may intentionally send to a valid B account without receiving B's private account details.

| Actor | Proposed permitted actions | Explicit boundary / negative test |
|---|---|---|
| Customer | Read own synthetic accounts and transfer history; initiate validated transfer from own account; retrieve own authorized transfer result | Cannot read another customer's private balance/history, debit another customer's source, use admin endpoints or bypass amount/funds checks |
| Application administrator | Read a redacted operational transfer/audit view; suspend/reactivate a synthetic account with a required reason and an audit event | No arbitrary balance edits, deletion/rewrite of completed transfers or audit history, unrestricted role assignment, or bypass of identity checks |
| Platform operator | Deploy reviewed versions, inspect redacted health/telemetry, perform approved backup/recovery procedures | Deployment permission grants no business API role. Privileged DB/cloud recovery access is separately restricted and audited; operator technical power is not assumed harmless |
| Notification worker | Process pending delivery for an existing transfer and update delivery status | Cannot initiate transfers, edit balances or expose private records to other recipients; account data is minimized in messages |
| Anonymous requester / probe caller | Only explicitly exposed minimal health responses and identity-provider sign-in flow | No private account/admin/audit data; diagnostic dependency details require internal authorization |

**Proposed admin acceptance AC-ADMIN-01:** an authenticated administrator can suspend an existing demo account with a reason; after suspension commits, new outgoing transfers from it are denied without changing balances. A normal customer cannot perform this action. Reactivation requires the same specific privilege and audit evidence. Suspension is not a reversal of completed transfers. This draft blocks new transfers involving a suspended source or recipient; reads of one's own history remain available. Ordering with an already in-flight transfer must follow a defined transaction order and be tested; no retroactive cancellation promised.

No admin endpoint directly changes authentication roles. Keycloak role provisioning for test users stays a separate restricted identity-administration task. All admin reads/writes require authorization and are audited as appropriate; audit views must be redacted and access-controlled. The admin feature is a proposal for review, not an already approved permission grant.

### B. Proposed health and failure behavior

Liveness asks whether the process is functioning; readiness asks whether this instance can currently serve its intended requests. Startup allowance prevents slow initialization from being treated as a running-process failure. Kubernetes can later use these separate signals; no manifests or endpoints exist now.

| Condition | Proposed behavior / future validation |
|---|---|
| Process works; PostgreSQL available | API can become ready after initialization; success probes reveal no credentials, account data or internal connection strings |
| PostgreSQL unavailable | Core account/transfer readiness fails; requests that cannot be served return controlled dependency errors. Never invent a zero balance or false transfer success |
| PostgreSQL unavailable but process still responsive | Liveness need not fail solely because the DB is down; avoid restarting every healthy process in an external dependency outage |
| Redis/notification delivery unavailable | Durable transfer work can continue under the proposed outbox decision below; pending notifications accumulate visibly. Worker readiness reflects its own required dependencies; do not claim delivery success |
| Identity proof cannot be validated | Fail protected access closed; never skip identity checks to keep a demo available. Provider outage does not automatically invalidate already verifiable tokens; key caching/rotation/outage rules need implementation tests |
| Process truly stuck / startup incomplete | Apply bounded startup/liveness policy later, separately from dependency checks; thresholds and timeouts set after measured local behavior |

**AC-HEALTH-01:** public health output is minimal; dependency diagnostics are internal/restricted. Later verify DB outage makes core readiness unhealthy without forcing liveness failure solely for DB outage, and restores readiness on recovery. Redis-degraded behavior is conditional on durable notification handoff and must be demonstrated, not assumed.

### C. Target application data flow and trust boundaries (all planned)

```mermaid
flowchart LR
  subgraph Clients[Untrusted client boundary]
    Customer[Demo customer]
    Admin[Business administrator]
  end
  subgraph Identity[Identity boundary]
    KC[Keycloak OIDC]
  end
  subgraph Runtime[Private application boundary]
    Edge[HTTPS ingress]
    API[NestJS modular API]
    Worker[Notification dispatcher and worker]
  end
  subgraph Data[Restricted data boundary]
    PG[(PostgreSQL: accounts, transfers, audit, request keys, outbox)]
    Redis[(Redis: async work)]
  end
  Customer -->|sign in| KC
  Admin -->|sign in| KC
  Customer -->|authenticated request| Edge
  Admin -->|privileged request| Edge
  Edge --> API
  API -->|validate identity via trusted keys| KC
  API -->|authorized transactional changes| PG
  PG -->|durable pending events polled| Worker
  Worker --> Redis
  Redis --> Worker
  Worker -->|mock delivery and status| PG
```

The key-validation arrow is a logical trust relationship, not a requirement for one synchronous Keycloak call per API request. Only validated tokens/claims are trusted; issuer, audience, signature and time validity must be checked in implementation. The polling arrow represents worker-initiated DB queries, not an autonomous database push. Redis work carries a reference/minimal payload, not a replacement durable ledger.

| Boundary | Assets / threat | Planned enforcement and later proof |
|---|---|---|
| TB1 Client to API/edge | Tokens, account IDs, request body; impersonation and unauthorized object access | HTTPS when exposed, token validation, ownership/role checks, schema/size/rate limits; negative API tests |
| TB2 API/worker to private data | Balances, history, audit/outbox, DB credentials | Private DB/Redis exposure, scoped credentials, transactions, constrained writes, encryption/secrets management by phase; verify denied unauthorized access |
| TB3 API to identity provider | Signing keys, issuer/audience, role claims | Trusted provider configuration, rotation and validation tests; do not trust caller-supplied actor/role IDs |
| TB4 Durable commit to async delivery | Pending events, duplicate or missing messages | Proposed outbox plus stable event identity/reconciliation; crash/duplicate/Redis-outage drills |
| TB5 Runtime to observability | Logs/traces/metrics, correlation IDs, audit views | Redaction, scoped dashboards/access/retention; scan diagnostic outputs and deny unauthorized reads |
| TB6 Engineer/CI/registry/GitOps to runtime | Source, image, deployment authority, cloud identity | Reviewed PRs, scoped CI/OIDC, scans, image digest/signature/policy and controlled promotion in later phases; demonstrate seeded rejection |

An account balance can be synthetic and still require integrity; availability, secrets and deployment authority are also protected assets. Separate namespaces alone are not proof of dev/staging/prod isolation; exact account/cluster/network separation belongs to later AWS/Kubernetes design.

### D. Delivery/operations target diagram (no pipeline currently implemented)

```mermaid
flowchart LR
  Engineer[Developer Git branch] --> PR[GitHub PR review and checks]
  PR --> CI[GitHub Actions tests and security gates]
  CI --> Image[BuildKit image plus SBOM/signature/provenance]
  Image --> ECR[ECR or approved local registry]
  CI --> Desired[Reviewed desired-state promotion in Git]
  Desired --> Argo[Argo CD reconciliation]
  ECR -->|approved image pulled by runtime| K8s[Local Kubernetes then approved EKS lab]
  Argo --> K8s
  K8s --> Telemetry[Metrics logs traces alerts]
  K8s --> Recovery[Encrypted backups and tested restore]
```

Argo CD reconciles desired state in Git; a new registry image does not by itself authorize deployment. Local development precedes cloud labs. Jenkins remains a comparison exercise; the exact blueprint stack remains intact. This diagram does not add services, deploy resources or claim security gates exist.

### E. Compact architecture decision records — proposed unless noted

These ADRs live here within the six-document layout. All six are ACCEPTED as design on 2026-11-12, superseding their draft status labels below; implementation qualifications and required tests remain open. The blueprint v1.1.0 records their authoritative summary.

| ADR | Context and proposed decision | Alternative and tradeoff | Status |
|---|---|---|---|
| P01-ADR-001 | Retain blueprint default NestJS modular monolith, PostgreSQL system of record and Redis async/cache role. Separate app modules; optional worker shares controlled codebase with distinct runtime identity | Spring Boot is allowed only by an explicit decision; multiple microservices add networking/deployment/consistency overhead before a useful baseline | Existing blueprint baseline; restated, not a new stack decision |
| P01-ADR-002 | Store balances/transfer, idempotency result, audit success evidence and pending notification event consistently in one PostgreSQL transaction. Serialize conflicting source changes using a scoped DB locking/check design, acquire account locks in stable order, recheck funds under that protection; use a nonnegative DB constraint as defense in depth | Conditional writes or serializable transactions are valid alternatives but require checked outcomes/retries. Plain application pre-read or an in-process lock does not coordinate multiple replicas | PROPOSED; ORM/query design, deadlock/timeout handling and concurrent tests required |
| P01-ADR-003 | Use a transactional outbox: commit durable notification intent with the transfer, dispatch asynchronously through Redis, retain durable state until delivery is resolved. Stable event IDs and idempotent mock consumers tolerate redelivery | A direct DB write plus queue publish has a crash window. A single synchronous send couples transfers to delivery. Outbox adds worker/reconciliation complexity; does not guarantee exactly-once external delivery | PROPOSED; no new broker/tool; persistence and crash tests required |
| P01-ADR-004 | Retain Keycloak/OIDC; API validates identity plus action/resource permissions. Use synthetic test users and controlled dev-only identities for earlier application tests; no publicly exposed insecure bypass. Full provider rollout remains Phase 12 | Custom password/auth system adds avoidable security work; trusting a UI check or actor header is unacceptable. Local tests may inject a test identity through an explicit test harness, isolated from deployed runtime | Baseline provider retained; test/integration approach PROPOSED; fail-closed deployment gate required |
| P01-ADR-005 | API core readiness depends on PostgreSQL, not successful notification delivery, only if ADR-003 recovery guarantee is implemented. Worker readiness depends on its required stores/queue. Liveness is process-oriented; admin actions are least-privilege and audited | Failing all API traffic on transient notification failure hurts availability; pretending durable notification recovery without evidence risks loss. Dedicated probes add configuration/tests | PROPOSED; no availability promise before failure drills |
| P01-ADR-006 | Local-first WSL/Docker, then kind or k3d; no paid AWS provisioning in current phases. GitHub Actions first, GitOps later as blueprint phases specify | Starting EKS now creates cost and operational complexity. Self-managed EC2 Kubernetes is a comparison, not equivalent managed EKS | Existing local-first baseline retained; no cloud spending authorized |

Proposed earlier application tests cover required business behavior before full identity infrastructure rollout. Phase 12 hardens actual Keycloak/OIDC integration; it does not permit an anonymously exposed application in the meantime. Immutable history means no ordinary business endpoint edits/deletes completed audit/transfer records; powerful database administrators still require restricted, audited access and restore procedures.

### F. Proposed request/data contract and unresolved implementation limits

- Single synthetic currency for the first application slice; positive integer minor units, never binary floating-point balances. Source/recipient must differ and exist; reject malformed amount, unsupported currency, zero/negative, noninteger and insufficient-funds requests without a completed transfer. Supported numeric upper bounds and safe serialization must be fixed and boundary-tested before money columns/API schema are implemented.
- Actor comes from validated identity. Caller cannot assign balance, role, completion state or audit fields through request payloads. Reject unknown/mass-assignment fields according to the explicit schema contract later.
- Scope idempotency identity to customer plus key and bind it to canonical transfer intent. Changed intent with a retained same key is a conflict. Simultaneous same-key requests may wait or return an explicit in-progress result, but never create two transfers. Proposed replay retention: at least 24 hours for the first local demo, subject to review; after expiry do not promise duplicate suppression. Client must reconcile an uncertain old request instead of blindly using a new key. Exact purge/status lookup/replay policy must be settled before implementation.
- Missing/expired/invalid identity produces a controlled authentication error. Authenticated but disallowed operations produce authorization denial; conceal unauthorized account existence where appropriate. Proposed HTTP contract: 401 invalid/missing authentication; 403 action denial or 404 object concealment consistently; 400 invalid schema; 409 idempotency-intent conflict or business-state conflict; 503 unavailable required dependency. Exact headers, response schema and object-concealment policy reviewed with endpoint tests; errors reveal no secrets or stack traces.
- Proposed local SRE learning targets, not achieved guarantees: a documented 99.5% availability SLO over a meaningful observation window; p95 valid account-read latency under 500 ms at a defined small local load; restore objectives RPO 24h / RTO 60 min for a synthetic-data drill. Measurement window/load, backup schedule and cost feasibility must be reviewed before publishing actual reliability claims. Thousands of customers remains a scenario, not a measured capacity result.

These defaults make tradeoffs reviewable now; the pending bounds/retention/HTTP details are explicit implementation-entry conditions, not excuses to install every future platform tool before coding. No production/compliance certification or real-money suitability is implied.

### G. Requirements-to-evidence plan — all execution pending

| ID / capability | Proposed positive/negative/failure evidence | Phase / status |
|---|---|---|
| IDENTITY / AC-AUTH-01/02 | Test-user sign-in and authenticated own-account request; reject anonymous/expired/altered proof, wrong issuer/audience and role escalation | Business tests Phase 03; real OIDC integration Phase 12; NOT RUN |
| ACCOUNTS / AC-READ-01 | Seed synthetic A/B; read own record/history; reject cross-customer read and mutation; DB outage returns controlled error, no invented zero | Phase 03; NOT RUN |
| AC-TRANSFER-01/02 | One atomic transfer; rollback before commit; reject malformed/zero/negative/excessive/same-account/suspended-account transfers; boundary-test amounts | Phase 03; NOT RUN |
| AC-TRANSFER-03 | Lost response after commit, same-key replay, changed intent, simultaneous duplicate, retained result after restart, retention boundary | Phase 03; NOT RUN |
| AC-TRANSFER-04 | Two distinct simultaneous spends from one source; preserve funds/nonnegative balances under both winner orders and deadlock/failure handling | Phase 03; NOT RUN |
| AC-AUDIT-01 | Consistent actor/action/outcome/time/correlation/transfer evidence; append-only business interface; reject unauthorized history alteration; redact logs/exports | Phase 03 and security hardening; NOT RUN |
| AC-NOTIFY-01 | Drop Redis/send after commit; recover pending event, duplicate delivery handling, terminal failure visible; no extra debit/credit or false delivery success | Phase 03/04 failure exercise; NOT RUN |
| AC-ADMIN-01 | Authorized suspend/reactivate with reason/audit; customer forbidden; outgoing/incoming suspended-account transfer denied; history preserved | Phase 03; NOT RUN |
| AC-HEALTH-01 | Process/DB/Redis outage distinctions; no public diagnostics/secrets; readiness recovery; no DB-outage-induced liveness restart loop | Phase 03 locally, Phase 06 probes; NOT RUN |
| DELIVERY / OPERATIONS | PR gates, seeded scan/policy rejection, signed/digest-pinned promotion, secrets retrieval, telemetry and restore/teardown drills | Blueprint Phases 04–17; NOT IMPLEMENTED / NOT RUN |

### H. Initial STRIDE-style risk register — every control is planned

STRIDE prompts review of spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege. Priorities below are qualitative estimates for this lab, not measured risk scores. One learner owns implementation, review and recorded evidence; role names identify the engineering responsibility.

| Risk | Boundary / category / priority | Concrete failure or abuse | Proposed mitigation and verification | Owner / residual risk / status |
|---|---|---|---|---|
| R01 | TB1/TB3 Spoofing; High | Forged/expired/wrong-audience token or actor-ID header impersonates customer | Trusted issuer/audience/signature/time checks; deny invalid proof; negative identity tests | App/security; key rotation/revocation window remains; OPEN |
| R02 | TB1 Tampering/Elevation; High | Customer changes account ID or mass-assigns admin/balance fields | Deny by default, schema allowlist, ownership/action checks; adversarial cross-account/body tests | App; authorization regressions require maintained tests; OPEN |
| R03 | TB2 Tampering; High | Concurrent overspend or duplicate replay creates invalid ledger state | Transactional writes, locked/guarded funds validation, request-key uniqueness/intent binding; coordinated rollback/replay/race tests | App/data; deadlocks/retry logic still need design; OPEN |
| R04 | TB2/TB5 Repudiation; High | Transfer or privileged action lacks attributable durable evidence; operator rewrites logs | Durable transaction-linked audit, scoped append/read permissions, external backup/evidence plan; crash and unauthorized-modification tests | App/platform; DB superuser remains powerful; OPEN |
| R05 | TB1/TB5 Information disclosure; High | Token, credentials, private data or connection string leaks in errors/logs/health | Redaction, minimal public probes, restricted diagnostics, synthetic data; pattern checks and unauthorized audit/log-access tests | Security/ops; screenshots/manual exports need care; OPEN |
| R06 | TB1/TB2 Denial of service; Medium | Oversized requests, unbounded history queries or expensive auth floods exhaust resources | Request limits, pagination, throttling and resource budgets; bounded load/failure tests and alerts | App/SRE; thresholds depend on measured capacity; OPEN |
| R07 | TB6 Elevation/Tampering; High | Stolen CI credential or malicious dependency deploys unreviewed image | PR controls, least-privilege OIDC, scans/SBOM/signature/digest promotion/policy; deliberate unsafe artifact rejection | Platform/security; trusted accounts/dependency compromise still possible; OPEN |
| R08 | TB4 Tampering/availability; High | Crash between commit and queue publish loses event, or duplicate event creates extra work | Proposed outbox/reconciliation and consumer deduplication; crash/Redis outage/replay drills | App/data; exactly-once external delivery not promised; OPEN |
| R09 | TB2 availability; High | Database loss, unusable backups or exposed data store | Private network/scoped access, encrypted backups, restore drill and recorded RPO/RTO; deny public access | Platform/SRE; recovery targets not validated; OPEN |
| R10 | TB6 cloud authority; High | Broad IAM/public data ports or forgotten cloud resources expose assets/incur cost | Reviewed IaC/IAM, private data endpoints, inventory, spend approval/timebox/teardown; scan plans and verify cleanup | Cloud/platform; cloud environment not inventoried; OPEN |

**Review result so far:** scenarios, planned controls and future verification are documented; controls have not been implemented or proven effective. No risk is marked mitigated solely because this table exists. Revisit after application tests and each platform phase.

### I. Cost, open questions and phase gate

Current activity creates no AWS resources and requires no paid service. Existing hardware/local Docker are assumed available; this is not an audited statement that the user's AWS account has no charges. Before any cloud lab: inspect current resources, price the chosen region/topology using current official rates, estimate EKS/compute/storage/LB/NAT/data-transfer costs, obtain explicit spend/timebox approval, and record teardown verification. A numerical AWS budget is intentionally deferred until a concrete lab is proposed; no unknown cloud spend authorized.

**Decisions requiring review now:** proposed admin suspend/reactivate behavior; transaction/audit/idempotency/outbox consistency and concurrency approach; minimal health/degraded-service contract; minor-unit/no-overdraft and retention/HTTP/reliability defaults. The six-document layout is preserved. Policy-engine, ingress API and AWS identity alternatives are deferred to their relevant blueprint phases with ADRs; they do not block Phase 02 fundamentals.

**Implementation-entry checks later:** select compatible supported Node/Nest/PostgreSQL/Redis versions from official docs, amount bounds/schema, durable idempotency replay lifecycle, mock delivery dedup/recovery, redacted audit retention and role grants. Do not claim a design is reproducible until its code/tests exist. Production topology and measured AWS estimate require their own reviewed lab design before provisioning.

**Phase 01 exit checklist:**

- [x] Canonical business scope, target stack and historical learning evidence reconciled.
- [x] Consolidated permissions, data/delivery diagrams, trust boundaries, proposed ADRs, acceptance-evidence map and initial risk register drafted.
- [x] Learner reviewed and approved the cohesive design on 2026-11-12. Prior introductory transfer reviews are recorded; independent implementation mastery is not claimed.
- [x] Accepted decisions recorded in blueprint v1.1.0; final document/link/whitespace/bounded credential checks passed 2026-11-12. Runtime tests NOT RUN.
- [x] Reviewed milestone f8e3f3c merged through PR #13 as a3ad424; clean main matching origin/main verified 2026-11-12.
- [x] Phase 01 complete 2026-11-12. Begin Phase 02 practical scripting; application work remains Phase 03.

**Troubleshooting review:** if a proposal implies Redis is the ledger, public health reveals database credentials, role separation prevents all privileged access, or a plan/table proves a control implemented, correct it before approval. The learner need not author new Markdown or install tools for this review.

**Sources consulted 2026-11-02:**

- [Kubernetes probe semantics](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [OWASP threat modeling guidance](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- [AWS transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- Existing transaction/idempotency references in earlier section entries.

These sources inform the design principles, not project-specific defaults or a claim that this lab uses their sample deployments. Final versions/setup/commands are verified when the learner implements each tool.

## Phase 02.1 — Local tooling automation (started 2026-11-12; success/failure checks passed 2026-11-13)

- Objective/why: turn repeated local tool checks into a small, readable Bash script; later extend with clear failures and combine Bash/Python/network checks and pre-commit into coherent milestones.
- Concept/fit: Bash runs and connects command-line tools; use Python for richer structured processing later. This first check verifies tool discovery, not Docker daemon health, AWS credentials or application readiness.
- Prerequisites inspected: WSL Linux repository and synchronized main at a3ad424; Bash, Git and Python discovery checked read-only. No new dependency installation required for this first exercise.
- Learner task: create feature/p02-local-tooling from current main, carrying these closeout notes. Create scripts/check-environment.sh in VS Code WSL with LF line endings. Start with a Bash shebang, a project heading using printf, pwd, and discovery of git/python3. Initial script now exists; learner reported root-path execution with Git/Python paths and exit 0. Independent Bash syntax check PASS; missing-tool drill pending.
- Verification planned: Bash syntax check, execution from project root and immediate exit-code inspection. Next increment handles missing commands explicitly and tests that failure path before this milestone is complete.
- Security/troubleshooting: no sudo, credentials, environment-variable dump or cloud calls. Missing paths indicate tool discovery issues, not permission to auto-install. CRLF can break shell scripts; verify VS Code shows LF. Invoking through bash initially avoids an executable-bit prerequisite; permissions follow in the Linux exercise.
- Completion criteria: learner-authored script reviewed, syntax/run/failure checks evidenced and exit codes understood. This step alone does not complete Phase 02. No per-answer commit or PR.
- Official reference: https://www.gnu.org/software/bash/manual/html_node/Invoking-Bash.html and https://www.gnu.org/s/bash/manual/html_node/The-Set-Builtin.html; local help command/help set inspected. Example task commands are not recorded as learner-verified execution.

### Phase 02.1 initial result and troubleshooting — 2026-11-12

- File inspected: scripts/check-environment.sh. Initial Bash syntax check PASS; learner reports execution from project root prints Git/Python paths and exits 0. This verifies command discovery, not runtime/service readiness.
- Actual failure: executing the root-relative scripts/check-environment.sh path while already in scripts/ looked for a nested directory. Return to project root or use check-environment.sh from that directory; no reinstall or file recreation needed. Exit 127 was the observed Bash file-open error in this attempt.
- Next small exercise: keep heading/location and replace separate discovery calls with a loop over git, python3 and optional extra arguments. Check each using command -v; print a useful diagnostic to stderr and exit 1 on absence. Verify normal and deliberately missing-tool outcomes before checkpoint. Shell arguments must be quoted; no eval, sudo, secret/environment dump or auto-install.
- Proposed learner test invocations are not yet verified: bash scripts/check-environment.sh and bash scripts/check-environment.sh securecloud_missing_tool_123. Successful initial commands actually evidenced: bash -n scripts/check-environment.sh; bash scripts/check-environment.sh followed immediately by echo $? from project root.

### Phase 02.1 explicit failure handling verified — 2026-11-13

- What/why/how: loop through git, python3 and optional extra arguments using quoted expansions. A command -v conditional controls explicit OK/ERROR messages and exit 1 on missing tools. Expected absence is handled by the conditional, rather than relying on set -e to provide a useful diagnosis.
- Verified file: scripts/check-environment.sh. Independent bash -n PASS. Learner ran bash scripts/check-environment.sh: OK for both tools, exit 0; bash scripts/check-environment.sh securecloud_missing_tool_123: ERROR for the added nonexistent tool, exit 1. No tool installation needed for this intentional failure drill.
- Review/security: arguments stay quoted and are looked up, not evaluated or executed. Error redirection to stderr is present in code; stdout/stderr capture was not separately tested. Discovery does not prove tool versions or service readiness. No credentials/network/cloud calls.
- Next Linux permissions exercise (not executed yet): current mode inspected as 0644/-rw-r--r--; owner can read/write, group/others can read, nobody has execute permission. bash filename reads a script; ./filename requests direct execution and needs execute permission plus a valid shebang. Learner adds only owner execute with chmod u+x, checks mode, and repeats positive/missing-tool tests through ./scripts/check-environment.sh. Expected mode 0744/-rwxr--r--; no chmod 777 or sudo needed. Official/local reference: chmod --help and the GNU Coreutils file-permissions manual.
- Section result: initial Bash tool check and failure drill complete. Executable permissions, Python, networking and hooks remain future practical work; no full Phase 02 completion or publication claimed.

### Phase 02.1 permissions result — 2026-11-13

- Learner added owner execute permission only. Actual mode inspected: 0744/-rwxr--r--; direct normal run returns 0, direct missing-tool run returns 1 with the expected message. Syntax and whitespace PASS independently. No need for sudo or permissions for all users.
- Verified learner commands: chmod u+x scripts/check-environment.sh; ls -l scripts/check-environment.sh; ./scripts/check-environment.sh and ./scripts/check-environment.sh securecloud_missing_tool_123, each execution followed immediately by echo $?. Permission-change execution is learner-reported, resulting mode independently inspected.
- Why: explicit bash invocation reads script text; direct execution needs execute permission and a valid interpreter line. Git preserves executable/non-executable status, not all owner/group/other bits; review staged file mode when the milestone is committed.
- Bash/permission increment complete, not published. Continue the same local-tooling milestone with structured Python output; do not start another branch or quiz-only PR.

## Phase 02.2 — Python structured environment report (verified 2026-11-13; publication pending)

- Objective/fit: build a small machine-readable JSON report for future local/CI evidence. Bash coordinates commands; Python is useful for structured data and validation. This supporting automation is not the NestJS application.
- Prerequisites: inspected Python 3.14.4 in WSL; no packages, virtual environment or install required for standard-library-only code. Alternative: Bash plus jq for JSON, but use the blueprint's Python learning requirement here.
- Learner task: create scripts/report-environment.py using json, shutil and sys. Discover git/python3 and optional extra command arguments with shutil.which; collect names/paths in a dictionary, serialize with json.dumps(indent=2), and return 1 if any path is None. Do not execute discovered tools or read credentials/environment dumps. Python None serializes to JSON null.
- Planned verification (not yet executed): normal invocation via python3 should emit valid JSON with paths and exit 0; the optional securecloud_missing_tool_123 name should appear with null and exit 1. Run from project root; keep four-space indentation and use python3, not bash, for the .py file. No executable-bit change needed when an interpreter is supplied.
- Completion criteria: saved code review, normal/missing-tool results and structured output validated. Then decide checkpoint readiness for the coherent local tooling milestone; Phase 02 still requires networking and hooks evidence. No new Q&As until results.
- Official docs consulted: https://docs.python.org/3.14/library/shutil.html#shutil.which and Python standard-library json/sys references. No learner Python commands are recorded as verified before results.

### Phase 02.2 verified result and milestone checkpoint — 2026-11-13

- Learner implemented scripts/report-environment.py with json/shutil/sys only. Normal python3 scripts/report-environment.py emitted Git/Python paths in JSON and exit 0; optional securecloud_missing_tool_123 emitted null and exit 1. Actual source reviewed; independent Python AST syntax check PASS without running implementation or producing __pycache__.
- What/why: dictionary holds name-to-path mappings; shutil.which returns a path or Python None; json.dumps produces machine-readable output (None becomes null). sys.argv[1:] preserves extra command arguments as Python strings. Explicit sys.exit(1) reports discovery failure; normal termination is 0.
- Security/limits: no third-party dependencies, shell execution, credential dump or cloud calls. Python reports external executable discovery; Bash command -v can also recognize builtins/functions, so equivalence is limited to this project's external tools. Checks do not validate versions, service health or permissions to use cloud resources. Optional repeated names become one JSON dictionary key; no claim of full CLI contract hardening.
- Troubleshooting: use python3 for the .py file, four-space indentation, project-root relative path and immediate echo $?; never infer success solely from well-formed output. Missing tool is an intentional failure test, not a reason to install it.
- Milestone checkpoint now prepared: five changed Markdown docs plus two scripts on feature/p02-local-tooling. Stage Bash executable mode and Python regular-file mode; review/commit/push/PR/merge together. Phase 02.1–02.2 implementation validated, publication pending; networking and pre-commit are next unfinished phase requirements. No additional quiz/PR per short answer.

### 2026-11-14 — PR #14 publication review: execute bit missing

PR #14 published both scripts as 9070caf, merge bb2e9c8 synchronized locally. Git tree inspection found Bash mode 100644; Python correctly remains 100644. Therefore the Bash direct-execution acceptance requirement is not complete despite successful pre-commit local tests. GitHub review/workflow/status lists were empty; no CI PASS claimed.

Actual root cause: repository-local core.filemode=false ignores filesystem execute-bit changes during ordinary detection/staging. The working file after synchronization is 0644. chmod changes the filesystem; the Git index separately determines committed mode. Explicit git update-index --chmod=+x scripts/check-environment.sh stages executable status even when automatic mode detection is disabled. Learner must first restore working permission with chmod u+x, then inspect git ls-files --stage for mode 100755 and git diff --cached --summary for mode change 100644 => 100755.

Fix on fix/p02-script-executable, preserving history and scope. Repeat direct success/missing-tool tests (0/1), review mode-only script change and four correction documents, then publish/merge/synchronize. These remediation commands are proposed, not executed by assistant or verified complete. Do not start networking until final committed mode is verified. No global config change, broad permissions or history rewrite needed.

### 2026-11-14 — PR #15 verified; local tooling milestone complete

GitHub PR #15 merged c34eca5 as 3a90475; clean synchronized main verified. Bash tree mode is 100755, unchanged content blob; Python remains 100644. Working Bash file is executable (0755 after checkout); Git preserves executable status, not all individual Unix permission bits. Remote diff is four correction docs plus mode-only change. Prior learner direct success/failure results and unchanged source remain valid; no new assistant implementation run or fresh-clone test claimed. Reviews/workflow/status entries were empty, not CI PASS. Tracked-mode defect is resolved, so networking may begin.

## Phase 02.3 — Networking: name resolution (positive/negative results verified 2026-11-14)

- Objective/why/fit: understand how a client obtains an IP address for a hostname before connecting to this project's future API/ingress. Successful resolution does not prove a listening TCP port, TLS validity, authentication or application health.
- Concept: DNS maps names to records including IP addresses. Linux system name resolution may consult /etc/hosts, caches and DNS via configured NSS services; getent exercises the system resolution path rather than being a dedicated DNS-protocol client. dig is a later alternative when direct DNS diagnostics are needed; no installation needed now.
- Prerequisites inspected: getent, curl and ss are available. Start feature/p02-networking-basics from main at 3a90475 and carry four closeout notes. No AWS resources, real credentials or repo application server required.
- Small learner task (proposed, not yet verified): getent ahostsv4 example.com followed immediately by echo $?; then getent ahostsv4 securecloud-test.invalid followed by echo $?. ahostsv4 requests IPv4 results; rows may repeat for STREAM/DGRAM/RAW socket types. Exact IP values can vary; do not hard-code them.
- Expected/negative test: valid public name returns address rows and 0; reserved .invalid name returns no rows and a nonzero not-found code (normally 2). This deliberate lookup failure is not a broken application. If the valid name fails, stop and share output; inspect current resolver/connectivity before changing DNS/VPN/firewall configuration. Do not disable security controls or expose credentials.
- Completion criteria for this increment: real positive/negative resolver output and exit codes reviewed, with resolution distinguished from service reachability. Group DNS, TCP/HTTP and TLS into one networking milestone; no PR for this short result. No new interview answers before learner evidence.
- References: installed getent --help; https://www.rfc-editor.org/info/rfc6761/ (.invalid namespace). DNS lookup exercise results NOT RUN by learner at introduction.

### Name-resolution results — 2026-11-14

Learner verified getent ahostsv4 example.com returns IPv4 address rows with exit 0; securecloud-test.invalid returns no rows with exit 2. Two IPs observed, with repeated STREAM/DGRAM/RAW types; neither repetition nor multiple addresses is an error. Do not pin future tests to the observed public IPs. Current branch feature/p02-networking-basics at 3a90475 verified. This proves the system resolver result, not direct DNS packet behavior or endpoint health.

### HTTPS HEAD request (learner result verified 2026-11-21)

- Objective/fit: distinguish name resolution, TCP connection, TLS and HTTP when diagnosing the future API/ingress. For this HTTP/1.1 HTTPS request the conceptual path is hostname resolution, TCP connection (normally destination port 443), TLS negotiation/certificate validation, then HTTP request/response. Configured proxies may change the route and who performs resolution.
- Tool/alternatives: curl is a command-line transfer client useful in debugging and automation; browser developer tools provide a graphical alternative, while Python requests would add an unnecessary dependency for this exercise. Installed curl 8.18.0 inspected; no installation required.
- Proposed learner command: curl --http1.1 --head --connect-timeout 5 --max-time 15 https://example.com then echo $?. --http1.1 selects HTTP/1.1; --head sends HEAD to request headers without the response body; connection timeout bounds resolution/connection/handshake phase, overall timeout bounds total transfer. These task commands remain unverified until learner output.
- Expected/limits: headers with an HTTP status line, normally successful example response and exit 0. curl success is transfer-level and does not by default reject HTTP 4xx/5xx; actual response status must also be inspected. A proxy CONNECT status is not the final origin status. This is not a financial API or end-to-end health test.
- Security/troubleshooting: default TLS peer/hostname validation stays enabled; do not add -k/--insecure to bypass an error. Share errors as-is before changing CA, proxy, DNS or firewall configuration. No tokens, credentials, installs or AWS resources. Dedicated connection/TLS negative drills follow after this result.
- Completion criterion for this increment: actual headers/error and immediate exit code reviewed, with transfer success separated from HTTP application result. No new branch/quiz PR. Official curl manual consulted: https://curl.se/docs/manpage.html .

### HTTPS HEAD result — 2026-11-21

Learner command curl --http1.1 --head --connect-timeout 5 --max-time 15 https://example.com returned HTTP/1.1 200 OK and exit 0. Header output identified HTML, GET/HEAD support and a cached Cloudflare response. Transfer succeeded and this HTTP result was successful; it is not an uncached-origin or project-API health test. alt-svc advertising HTTP/3 does not mean this explicitly HTTP/1.1 request used HTTP/3. No insecure flag shown; TLS negotiation/certificate details not separately captured.

### TCP listener and connection refusal (verified learner result 2026-11-21)

- What/why/fit: a port identifies a service endpoint on a host. A listening TCP socket accepts connection attempts; if no service listens, connection can fail before any HTTP response exists. This helps diagnose an unstarted API or wrong port later.
- Tool/prerequisites: ss lists socket information; -l selects listening, -t TCP, -n numeric addresses/ports. Existing ss/curl inspected; no install needed. Python socket inspection is an alternative, but ss directly teaches the Linux network diagnostic.
- Learner first inspects ss -ltn 'sport = :18080'. Header only means no matching TCP listener at that instant. If a listener row exists, stop and share output; do not terminate an unrelated service. A race is possible between inspection and request.
- If no listener: curl --noproxy '*' --head --connect-timeout 3 --max-time 5 http://127.0.0.1:18080 then immediate echo $?. 127.0.0.1 is this WSL network environment's loopback; 18080 is an unprivileged demonstration port, not an assumed permanent free port. --noproxy '*' keeps the local drill off configured proxies. HTTP intentionally isolates connection behavior; no TLS expected in this drill.
- Expected negative outcome: connection error and curl exit 7, without an HTTP status line. Exit 28 would mean timeout and needs separate interpretation; an HTTP response means some service was reachable. A deliberate refusal is a passed negative test, not evidence of broken project code.
- Security/completion: no listener started, public access, sudo, config changes, credentials or cloud provisioning. Learner supplies listener output and actual curl error/code; mentor reviews before advancing. Do not infer TLS or app correctness. Official curl exit-code reference: https://curl.se/docs/manpage.html#exit-codes . All drill commands remain proposed until learner results.

### TCP failure result — 2026-11-21

Learner ss output contained only the listening-socket header for port 18080. Local no-proxy curl then failed immediately with error/exit 7 and no HTTP response. Intended negative case PASS: distinguish connection failure from a server-returned HTTP error. No server was started or stopped and no packet capture performed; the result alone does not characterize every network/firewall failure.

### Expired TLS certificate rejection (learner result verified 2026-11-21)

- What/why/fit: TLS protects traffic and authenticates the server using certificate validation, including hostname/trust and validity periods. A server can be reachable yet have an expired certificate. The future HTTPS ingress must not be made to pass by disabling verification. Application login/authorization remain separate controls.
- Prerequisites/alternatives: existing curl supports HTTPS; use the intentionally expired test endpoint listed by BadSSL. A local openssl-generated expired certificate/server would require more setup and is unnecessary for this small first rejection drill. No dependency installation, account or credentials needed.
- Proposed command: curl --http1.1 --head --connect-timeout 5 --max-time 15 https://expired.badssl.com followed immediately by echo $?. Expected certificate-expired error and usually exit 60, rather than a successful origin HTTP response. Read actual error text: exit 60 covers peer authentication failures, not only expiry.
- Security/troubleshooting: leave verification enabled; no -k/--insecure, custom trust-store install, clock change or proxy bypass. A timeout, DNS error, proxy error or successful replacement certificate is different evidence, not an automatically passed certificate test. Share exact output before any environmental change. No sensitive data transmitted. If an HTTPS proxy prints CONNECT headers, those do not establish origin TLS success.
- Completion criterion: learner demonstrates certificate rejection and distinguishes it from the prior connection/7 and HTTPS-200/0 cases. Then prepare the combined networking milestone checkpoint after documentation/security review; pre-commit remains pending before Phase 02 completion. No quiz-only PR.
- Official references consulted: https://badssl.com/ (expired test link) and https://curl.se/docs/sslcerts.html (default certificate verification). Proposed exercise not executed by assistant or claimed passed before learner results.

### Networking milestone results and checkpoint — 2026-11-21

Learner expired.badssl.com command returned curl 60 with the explicit OpenSSL reason certificate has expired (10), no origin HTTP response. Intended negative certificate-validation check PASS. Do not bypass the rejection or treat it as a broken lab. This proves the observed expiry rejection, not all trust/hostname/revocation policies.

| Layer / case | Learner-observed result | Meaning / limit |
|---|---|---|
| System IPv4 resolution: example.com | Address rows; exit 0 | Name resolved, possibly through NSS/cache/local sources; not service health |
| Reserved securecloud-test.invalid | No rows; exit 2 | Intended name-not-found case |
| HTTPS HEAD example.com | HTTP/1.1 200 OK; exit 0 | Successful public HTTPS response/transfer, not project API evidence |
| Loopback 127.0.0.1:18080 | No matching listener; connection failure/7, no HTTP status | Intended connection failure before HTTP; no packet capture |
| HTTPS HEAD expired.badssl.com | Expired certificate error/60, no origin HTTP status | Certificate rejected without bypassing verification |

Commands and outputs are recorded in this section and progress log. No further network reruns required without changes or unresolved concerns. Three interview Q&As cover resolution vs health, HTTP vs process status and certificate rejection. Introductory networking exercises complete; four-document checkpoint on feature/p02-networking-basics pending learner commit/PR/merge/sync. No new implementation or script added; this milestone captures practical command evidence. Tooling closeout notes from PR #15 are included. Next after publication verification: pre-commit hook setup and positive/negative drills; full Phase 02 remains incomplete until that evidence exists.

### Networking publication closeout — 2026-11-21

GitHub PR #16 merged networking evidence commit ad4aba9 as be5ba1f; remote four-document diff and clean synchronized main independently verified. Committed whitespace PASS. Reviews/workflow/status entries empty, not CI PASS. Introductory networking milestone complete; no project API deployed or tests of application readiness inferred. Current exact next task is pre-commit, not another networking quiz/PR.

## Phase 02.4 — Pre-commit developer checks (manual validation passed 2026-11-22; checkpoint pending)

- Objective/what/why: pre-commit manages local Git hooks that run selected checks before commits, catching common defects early. Use it here for reproducible developer checks; it complements later GitHub Actions rather than enforcing server-side policy by itself. Git hooks are local and can be bypassed; a config in Git alone does not install them for another clone.
- Alternatives: hand-written .git/hooks scripts or another hook manager can work, but the blueprint explicitly includes pre-commit for multi-language configuration and reusable environments. Python standard-library-only application helper scripts remain dependency-free; this is a development tool.
- Prerequisites inspected: pre-commit/pipx absent; Python venv CLI available (creation and pip bootstrap untested), .venv absent and ignored, no existing pre-commit hook file. Branch chore/p02-pre-commit from main be5ba1f proposed; carry four closeout docs.
- Small learner task: write requirements-dev.txt containing pre-commit==4.7.0; create .venv with python3 -m venv .venv; install using .venv/bin/python -m pip install -r requirements-dev.txt; verify .venv/bin/pre-commit --version and git status. These setup commands are proposed, not recorded as successfully run. Explicit environment paths avoid activation/PATH ambiguity and system package changes.
- Version/source: official docs/PyPI checked 2026-11-21 list 4.7.0, Python >=3.11. Previously inspected Python 3.14.4 meets that requirement. Top-level pin records the tool version; it is not a transitive hash-locked environment. Official references: https://pre-commit.com/ and https://pypi.org/project/pre-commit/ .
- Expected/security: version pre-commit 4.7.0; only requirements-dev.txt plus four docs appear in Git status, .venv stays ignored. No sudo, global pip, credentials or AWS activity. Hook config/revisions execute code, so review/pin them before install; no config or hook installed in this step.
- Troubleshooting: if venv reports ensurepip/python-venv unavailable, stop and share the exact error before proposing a distro package install. If download/certificate/proxy fails, inspect the error without --trusted-host or disabling TLS. Do not recreate/delete an unexpected existing environment blindly.
- Completion criteria for setup increment: learner-created file reviewed, isolated installation/version evidenced, ignored environment confirmed. Full section additionally needs reviewed config, installed Git hook, clean run, seeded-defect rejection/fix/re-run and one combined checkpoint. No install-only PR or new hook interview answers before evidence.

### Isolated tool verification and next config task — 2026-11-22

- Verified: requirements-dev.txt is pre-commit==4.7.0; .venv/bin/pre-commit --version prints 4.7.0; git check-ignore .venv/ prints .venv/. chore/p02-pre-commit at be5ba1f, expected status/remote and empty staging confirmed. No existing hook or custom hooksPath at inspection. Tool installation is distinct from installing/configuring its Git hooks.
- Next proposed config (learner writes, not yet saved): root .pre-commit-config.yaml, repos entry https://github.com/pre-commit/pre-commit-hooks, rev v6.0.0, hook IDs check-yaml, check-ast, end-of-file-fixer, trailing-whitespace, detect-private-key, check-shebang-scripts-are-executable. Upstream release/README inspected: https://github.com/pre-commit/pre-commit-hooks/releases/tag/v6.0.0 . Release tag is a version pin, not an immutable content hash.
- Why these checks: YAML/Python syntax; one final newline; no trailing whitespace; common private-key material detection; executable status for shebang scripts. They do not validate app behavior, replace the planned Gitleaks/security gates or prove all secrets absent. Executable status must still be verified in the staged Git tree when core.filemode=false.
- Proposed commands (NOT RUN): .venv/bin/pre-commit validate-config; .venv/bin/pre-commit install; .venv/bin/pre-commit run --all-files; .venv/bin/pre-commit run --files .pre-commit-config.yaml requirements-dev.txt. --all-files selects tracked files, so explicitly include new untracked config/requirements for baseline coverage. Validate-config checks pre-commit config semantics, not just generic YAML.
- Expected: installation reports .git/hooks/pre-commit, first run initializes/downloads the pinned hook environment, applicable checks PASS. Hook-specific no-files skip is normal only when that type is genuinely absent. EOF/whitespace hooks may fix formatting and return 1; review git diff, rerun, and include only intended fixes at checkpoint. No sudo, TLS bypass, broad file exclusions or skipped security checks.
- Next after baseline evidence: controlled temporary defect test without real secrets, prove rejection/fix/re-run and Git integration. No disposable test fixture committed. Full Phase 02/pre-commit completion not claimed yet.

### Hook baseline result — 2026-11-22

- Saved six-hook .pre-commit-config.yaml reviewed and independently validate-config PASS. Learner hook install succeeded; executable .git/hooks/pre-commit inspected to call project .venv Python and expected pre_commit/config. Local hook is not tracked in Git; another clone must install its own hook.
- Learner --all-files run passed all applicable checks with exit 0. check-yaml skipped because config was untracked, not because YAML checking was broken. Explicit --files .pre-commit-config.yaml requirements-dev.txt passed YAML and applicable checks with exit 0; Python AST skip is appropriate for those file types. No test failures or code changes inferred beyond shown outputs.
- This is a clean baseline, not proof of rejection. Next controlled drill (NOT RUN): create currently absent .precommit-drill.txt with synthetic trailing spaces; run .venv/bin/pre-commit run trailing-whitespace --files .precommit-drill.txt, expect it to remove spaces and return 1; repeat, expect PASS/0. Remove only the disposable fixture afterward and verify status. printf writes the exact whitespace reliably; explicit --files permits checking an untracked fixture. No real keys/secrets needed.
- Fixer exit 1 means changes require review, even if automatically repaired; it is not a crash. Actual Git commits must pass their hook checks, and later CI will provide independent enforcement. No fixture or hook run by assistant; no commit attempted yet. Final milestone review will include config/requirements plus four docs and exclude .venv/.git/hooks/test fixtures.

### Controlled fixer drill verified and milestone ready — 2026-11-22

Learner targeted trailing-whitespace on the temporary synthetic fixture: first run Failed with automatic fix and exit 1, second Passed with exit 0. Cleanup confirmed independently. A fixer failure after modifying a file is a review/re-stage signal, not a reason to disable it. No actual secret/private key was used or temporary fixture retained.

Verified local setup is pre-commit 4.7.0 in ignored .venv, requirements-dev.txt pin, upstream six-hook config v6.0.0, executable local Git hook and manual clean/failure/fix/re-run evidence. Another clone must create/install its environment and run pre-commit install; .git/hooks and .venv do not travel in Git. Changes run in isolated hook environments downloaded from the pinned upstream tag; this version pin is not a transitive hash lock.

Final learner checkpoint stages .pre-commit-config.yaml, requirements-dev.txt and four docs, then runs .venv/bin/pre-commit run --all-files and inspects diff/cached content. With new YAML/requirements staged, --all-files includes them. If formatting modifies a file, review/restage only intended changes and rerun; a stale staged copy is not sufficient. Normal git commit must invoke the installed hook without --no-verify/SKIP; capture output. Full Phase 02 gate remains pending actual commit-hook execution plus PR/merge/main verification. CI gates and exhaustive security failure drills are not implemented by this local setup.

Checkpoint commit: chore(p02): add pre-commit developer checks. Six files only; no .venv, .git/hooks, synthetic fixture or credentials. After checkpoint verification audit canonical Phase 02 requirements and begin Phase 03 small NestJS API slice with supported toolchain checks. No application dependencies or AWS resources installed at this point.

### Pre-commit publication verified; final evidence pending — 2026-11-22

PR #17 merged 33f99c4 as cf37e50; remote six-file diff and clean synchronized main verified. Config validity, tool version, installed local hook and committed Bash mode remain correct. Prior manual baseline/defect results stand; no additional functional reruns needed for unchanged content.

Original automatic hook output from git commit was requested but not supplied. The merged commit proves publication, not which local hooks ran. Request original output before Phase 02 closeout, without inferring bypass or requiring an artificial commit. If unavailable, agree equivalent integration validation and label the evidence accurately. No Phase 03 setup or cleanup-only PR yet.

### Phase 02 final evidence assessment — 2026-11-22

A new empty-index git commit attempt on main invoked the installed hook automatically, skipped every check for lack of staged files and created no commit. Unstaged closeout notes were temporarily preserved/restored by pre-commit. This is not original 33f99c4 output and not a successful staged-content check. Combined with earlier full-file manual passes, controlled failure/fix/re-run and verified PR #17 merge/sync, it demonstrates check functionality, Git integration and publication separately. Phase 02 is complete on that complementary evidence; historical original-commit hook execution stays unknown. No artificial commit or extra documentation-only PR required.

## Phase 03.1 — First API milestone (Linux toolchain verified 2026-11-22; starter pending)

- Objective/fit: prepare a native Linux runtime before generating the smallest runnable NestJS API. Node.js runs JavaScript; TypeScript is compiled/tool-transformed for execution. npm installs packages and runs project scripts. NestJS provides the structured API framework chosen in the blueprint; Spring Boot remains only an explicitly approved alternative, not a second backend to install.
- Existing nvm is a per-user Node version manager; loading its shell function exposes managed Linux Node/npm versions. Alternative setup methods include distro packages or official binaries, but do not introduce another manager before inspecting this existing installation. Exact runtime/CLI pins to be recorded after verification.
- Actual read-only discovery: no node in this noninteractive shell; npm resolves to Windows /mnt/c/Program Files/nodejs/npm (11.20.0). nvm not loaded, but ~/.nvm/nvm.sh exists. User interactive shell can differ. Mixing Windows npm with WSL project dependencies creates platform/path ambiguity; verify native Linux node and npm before package commands.
- Proposed learner task (NOT RUN): git switch -c feature/p03-api-baseline from current cf37e50 with four notes carried; source "$HOME/.nvm/nvm.sh"; nvm ls; command -v node npm; node --version; npm --version. Source loads the existing manager in the current shell; listing/paths/versions inspect local tools without installing or changing project dependencies. Errors/none are diagnostic evidence, not instruction to use Windows npm.
- Official docs consulted: https://nodejs.org/en/about/previous-releases and https://docs.nestjs.com/first-steps . Node 26 is LTS; current generator/runtime requirements will guide a compatible pin after results. No Node install, Nest CLI, API scaffolding, database, Redis, hosted observability or cloud resources created now.
- Completion criteria for preflight: learner shell paths/versions verified, supported runtime selected and documented; then one small API scaffold/build/test/run step, later accounts/data increments. No preflight-only PR or new interview answers before learning. Troubleshoot missing tools by loading existing nvm first; no sudo/global npm installs or deleting host installations.

### Node/npm result and first scoped generator task — 2026-11-22

- Learner loaded existing nvm; Node v24.21.0 and npm 11.19.0 resolve under the same Linux ~/.nvm/versions/node/v24.21.0/bin prefix. Native WSL toolchain preflight PASS; no upgrade/install needed. Branch feature/p03-api-baseline at cf37e50 independently verified.
- Choose root .nvmrc containing 24.21.0 so future shells can nvm use the intended version. Existing .nvmrc and apps/api checked absent. This is a runtime pin, not a package lock or automatic installation.
- Next proposed learner command (NOT RUN): npx --yes @nestjs/cli@12.0.15 new securecloud-api --directory apps/api --skip-git --skip-install --package-manager npm --type cjs --no-observe --skip-skills. CLI options verified in published 12.0.15 tarball without executing it. npm metadata/official current docs consulted; Node 24.21.0 meets runtime/generator prerequisites. --yes accepts fetching that pinned generator; it does not approve app deployment.
- Why/where: Nest starter supplies source modules/controller/service, tests and package/config files to inspect. apps/api isolates generated application files from root learning docs; --skip-git avoids nested repository; --skip-install allows manifest review before app dependencies. npm is the selected package manager, CommonJS uses Jest (ESM/Vitest is an alternative); strict TypeScript and tests retained. --no-observe/--skip-skills avoid adding optional hosted observability or agent integrations outside current scope. No full financial system or platform generated.
- Verification/completion for this increment: learner generator succeeds, apps/api contains src/test/package.json/config files and root Git status shows only intended additions plus carried notes. Inspect any app-local template documentation/instructions too. No package-lock/build/test/server success expected before install. Do not create credentials/accounts or accept overwrite prompts. Any unexpected prompt/error requires review before proceeding.
- Later same milestone: inspect manifests, pin/review dependencies and lockfile, install, explain bootstrap/module/controller/service, bind server to 127.0.0.1, build/test and verify one small endpoint. Root .gitignore already ignores node_modules; build/test outputs must be reviewed before first run/checkpoint. No scaffold-only PR or new unlearned interview answers.
- References: https://docs.nestjs.com/first-steps ; https://docs.nestjs.com/cli/usages ; published npm @nestjs/cli 12.0.15 metadata/tarball. No generator or package-install command executed by assistant.

### Starter review and dependency setup task — 2026-11-23

- Verified files exist in apps/api and .nvmrc pins 24.21.0. No nested Git repo/dependencies/lockfile. Source request flow: main.ts bootstraps AppModule; module registers controller/service; AppController maps GET / and calls AppService, which returns Hello World. Generated unit/e2e test intentions are not executed results.
- TypeScript build configuration narrows rootDir to src for build; actual emitted paths/build still require verification. Jest configuration and CommonJS loader are present. Before runtime, restrict the generated listener to 127.0.0.1; no app started now. Root ignore covers node_modules; dist/coverage/build metadata need review before tests.
- Manifest review found optional scripts.deploy=nest deploy and devDependencies.@nestjs/mau outside this project's reviewed Terraform/CI/GitOps deployment plan. Proposed learner command from apps/api: npm pkg delete scripts.deploy devDependencies.@nestjs/mau. This edits those two JSON keys only. No deployment command or hosted account setup authorized by the template.
- Proposed learner next: npm install then npm ls --depth=0, return to project root, git status --short --branch. Commands NOT RUN/verified yet. Install resolves declared dependency ranges into node_modules and package-lock.json; lockfile must be reviewed/committed later while dependency directory stays ignored. npm ci is for later reproducible lockfile installs, not before a lockfile exists.
- Compatibility checked against current registry metadata for Node/Nest/Jest/ts-jest/TypeScript ranges; actual install/peer/audit outcomes pending. Do not resolve errors using --force/--legacy-peer-deps or blindly run audit fix. Share complete warnings/errors. API build/test/start commands follow only after actual installation review.
- Generated apps/api AGENTS.md/README contained inaccurate Observe/Mau guidance. Assistant corrected Markdown only to inherit root canonical stack and actual starter state; no code or package manifest changed by assistant. --skip-skills did not suppress the generator's standalone AGENTS template. No Observe dependency/module found; never follow generated production telemetry claims as evidence or setup authorization.
- Completion criterion: two unwanted manifest keys absent, dependencies installed using verified Linux toolchain, actual top-level tree/lockfile and reported audit outcomes reviewed. This does not complete the runnable API milestone. Source/runtime/tests next; no commit yet.
- References: https://docs.npmjs.com/cli/v11/commands/npm-pkg/ and https://docs.npmjs.com/cli/v11/commands/npm-install/ . No dependency install or package lifecycle script executed by assistant.

### Dependencies inspected; next build/test task — 2026-12-02

- Actual manifest cleanup verified: no deploy script or Mau dependency. node_modules and package-lock.json exist; modules ignored, lockfile retained for Git. Inspected v3 lock metadata matches manifest/top-level tree; Nest 12.6.3 family, CLI 12.0.15, TypeScript 6.0.3, Jest 30.5.2 and ts-jest 29.4.15. Download hosts inspected as registry.npmjs.org; no Mau/Observe records. No install-audit transcript, build or tests supplied.
- Why lockfile: package.json ranges describe allowed versions; package-lock.json records the resolved dependency graph. Later npm ci uses the lockfile for repeatable installation; do not commit node_modules or claim full supply-chain verification just from consistent metadata.
- Learner next edit (NOT YET SAVED): main.ts app.listen gets explicit '127.0.0.1' second argument. It restricts the development listener to loopback; later containers need a separately reviewed bind address. Root .gitignore gets /apps/api/dist/, /apps/api/coverage/, /apps/api/*.tsbuildinfo for generated JS, coverage and incremental metadata. Source/tests/lockfile remain versioned; no code or ignore edits made by assistant.
- First proposed validation: npm audit then echo $? from apps/api. Read-only advisory check contacts configured registry; default exit 0 means no findings reported under that run's policy, not a security guarantee. Nonzero/findings require review before further steps; do not run automatic audit fix or bypass peer checks. Official reference: https://docs.npmjs.com/cli/v11/commands/npm-audit/ .
- If audit clean, proposed sequential commands: npm run build; npm run lint; npm test -- --runInBand; npm run test:e2e -- --runInBand. All are NOT RUN at introduction. build compiles TypeScript, lint checks source, unit test covers controller/service response and e2e exercises HTTP routing in a test app. --runInBand runs Jest serially for predictable local output. Stop on first failure; do not suppress diagnostics.
- Completion evidence: actual audit result, saved bind/ignore edits and build/lint/test output with counts, generated output paths/ignore status verified. Then explain source wiring and start a persistent local server for curl/listener checks. No server startup, database or cloud now. Tests only cover sample starter behavior, not financial/auth controls.

### Audit failed: transitive tooling dependencies — 2026-12-02

- Learner full npm audit: 18 moderate reported findings, exit 1. Paths include Jest and coverage tooling that depend on vulnerable glob/minimatch copies. A transitive dependency is installed by another package; a parent may be reported as metavulnerable because its dependency chain remains affected. Count is not 18 demonstrated business-code exploits.
- Read-only lockfile review: affected glob 13.0.7/10.5.0 and nested minimatch 10.2.6/9.0.9 are marked development-only. Top-level minimatch 11.0.9 does not remove older nested copies. Runtime-only audit is still needed, and development/build/test dependencies still deserve remediation.
- Supplied official GitHub reviewed advisory ranges/patches inspected, including glob ignore-pattern fix at 14.0.6 and minimatch escape fix at 11.0.8. Cancellation advisory separately patches glob 13.0.7, which does not mean that version is free of other advisories. No blanket major override selected; first inspect npm's compatible parent/dependency update proposal.
- Next learner commands from apps/api (NOT RUN yet): npm audit --omit=dev, echo $?; npm audit fix --dry-run, echo $?. First separates runtime scope; second previews remediation without modifying installed dependencies/lockfile. A preview is not a repaired audit, and findings may remain visible/nonzero. Official reference: https://docs.npmjs.com/cli/v11/commands/npm-audit/ . Share outputs before applying updates.
- Local learner edits now inspected: explicit loopback listener and scoped generated-output ignores are saved. Keep build/lint/test/runtime paused at this gate. After actual reviewed remediation, validate dependency tree/lockfile plus full/runtime audits and then run planned build/tests. No change to source, package files or installed dependencies by assistant.
- Advisories: https://github.com/advisories/GHSA-3g3m-2fjr-6pw4 ; https://github.com/advisories/GHSA-qxr8-q827-836c ; https://github.com/advisories/GHSA-g3hv-75wg-m249 ; https://github.com/advisories/GHSA-c859-jr93-m5j4 . No clean audit or security mitigation claimed yet.

### Audit scope and reviewed remediation candidate — 2026-12-02

- Runtime-only learner audit: 0 findings/exit 0. Full development tree remains unresolved. Dry-run proposed downgrading Jest 30.5.2 to 30.4.2 and selecting older glob/minimatch copies still inside advisory ranges. Added/changed counts are simulated; inspected lock remains unchanged. Preview exit 1/current-tree advisory output is not proof of the exact post-install finding count.
- Parent constraints inspected: Jest reporters/config/runtime use glob ^13.0.6; test-exclude 7.0.2 uses glob ^10.4.1/minimatch ^10.2.2. Jest latest is still 30.5.2. Fixed candidate glob 14.0.6 and minimatch 11.0.10 support this Node version; CommonJS exports/public API declarations and actual parent call sites reviewed read-only. No claim of functional compatibility until tests.
- Proposed parent-scoped overrides (learner writes with npm pkg set): overrides.@jest/reporters.glob=14.0.6; overrides.jest-config.glob=14.0.6; overrides.jest-runtime.glob=14.0.6; overrides.test-exclude.glob=14.0.6; overrides.test-exclude.minimatch=11.0.10. They select fixed transitive versions rather than removing audit checks or downgrading Jest. This crosses parent major-version ranges and is intentionally provisional; do not label it fully safe merely because npm installs it.
- Proposed learner install and validation: npm install (no --force/--legacy-peer-deps), npm audit plus immediate echo $?, npm audit --omit=dev plus echo $?, npm ls jest glob minimatch. Actual lockfile/installed versions must be reviewed. Stop and report dependency errors. No overrides or installation applied by assistant.
- Once both audits are satisfactory, run build/lint/unit/e2e and coverage (npm run test:cov -- --runInBand) because test-exclude/Jest coverage paths changed. Coverage validation must exercise actual instrumentation, not just a passing empty report. Reproducible npm ci validation follows before milestone checkpoint.
- Removal/review condition: remove these overrides when upstream parents adopt fixed versions, after audit/tests/coverage pass without them. Review at upgrades; keep this dated rationale visible. Scope does not change the blueprint stack. Official npm override semantics: https://docs.npmjs.com/cli/v11/configuring-npm/package-json/#overrides ; fixed glob release: https://github.com/isaacs/node-glob/releases/tag/v14.0.6 .

### Remediation audits passed; compatibility and install-script review next — 2026-12-02

- Learner scoped overrides installed; full/runtime-only audits both report 0 findings/exit 0. Tree/lock reviewed: Jest 30.5.2 retained; targeted glob 14.0.6 and test-exclude minimatch 11.0.10, other compatible safe deduped 11.0.9. This clears the reported advisory gate for this run, not functional compatibility. Override rationale/removal condition above remains active.
- npm install warning is separate: @parcel/watcher@2.6.0 install script lacks allowScripts approval. Actual manifest/helper and loader inspected: source-build helper invokes node-gyp only under build-from-source configuration; loader prefers the installed matching Linux prebuilt package. Presence alone is not a successful native-load or watch-mode test. Do not convert a clean audit into blanket script trust.
- Next read-only learner inspection: npm install-scripts ls from apps/api (not approve/deny). Official reference https://docs.npmjs.com/cli/v11/commands/npm-install-scripts/ . ls lists pending install-script policy without editing package.json. Leave approval unchanged for initial build/tests; if native failure occurs, inspect exact requirements/source before a narrowly scoped decision.
- Planned learner tests now permitted after clean audit: npm run build; npm run lint; npm test -- --runInBand; npm run test:e2e -- --runInBand; npm run test:cov -- --runInBand. Execute one at a time and stop at failure. Build validates compile, lint source/type rules, unit/e2e sample behavior, coverage exercises changed Jest/test-exclude paths. These commands are not yet recorded as passing. Private financial/auth modules do not exist yet.
- No persistent server start or commit before results. Confirm actual output paths are ignored and test/coverage counts meaningful after execution. Later evaluate lockfile-driven npm ci and local listener/endpoint behavior. No new dependency or source edits by assistant.

### Starter compatibility checks passed — 2026-12-02

- Learner verified from apps/api: npm run build; npm run lint; npm test -- --runInBand; npm run test:e2e -- --runInBand; npm run test:cov -- --runInBand. Build succeeded; lint has 0 warnings/errors; unit, E2E and coverage each passed one suite/one test. Generated dist/main.js and coverage/coverage-final.json exist and are ignored.
- Why: compilation/lint validate source and types; unit tests exercise the controller/service; E2E initializes the Nest application; coverage exercises the remediated instrumentation dependency chain. Aggregate coverage is 54.16% statements, 50% branches, 75% functions, 50% lines. This is starter evidence, not financial feature coverage. Bootstrap/module gaps do not justify manufactured tests solely to reach 100%.
- Next learner task (NOT RUN): npm install-scripts deny @parcel/watcher explicitly persists a blocked script policy. The installed Linux prebuilt is available and the checks above passed without approving a native build. Revisit if a future platform or source-build requirement changes; never approve all scripts to silence a warning. npm install-scripts ls verifies pending decisions; inspect package.json for the saved false entry. Reference: https://docs.npmjs.com/cli/v11/commands/npm-install-scripts/ .
- Planned live check (NOT RUN): inspect ss -ltn 'sport = :3000' before starting; if free, run PORT=3000 npm run start:prod from apps/api. In a second terminal inspect the listener and request / and /not-a-route with curl --noproxy '*' --connect-timeout 3 --max-time 5 -i. Expect 127.0.0.1:3000, HTTP 200/Hello World! and HTTP 404. curl without --fail returns 0 for an HTTP 404 when the exchange succeeds. Stop with Ctrl+C and confirm the listener disappears. Do not kill an unidentified existing listener.
- Troubleshoot by sharing actual startup/bind/request errors. Do not widen the binding, bypass checks or install native build tools without diagnosing a demonstrated need. VM Modules warnings were observed with passing Jest runs; do not suppress them as a substitute for review. Live behavior, watch mode and npm ci remain unverified.

### Compiled server and script policy verified — 2026-12-02

- Learner ran npm install-scripts deny @parcel/watcher, npm install-scripts ls and npm pkg get allowScripts. Saved false policy inspected; no unreviewed scripts reported. This does not establish watch-mode functionality.
- With port 3000 initially free, PORT=3000 npm run start:prod from apps/api successfully ran dist/main. ss -ltn 'sport = :3000' confirmed 127.0.0.1:3000; the peer wildcard is not the bind address. curl --noproxy '*' --connect-timeout 3 --max-time 5 -i requests returned 200/Hello World! for / and 404 JSON for /not-a-route. Both exit codes were 0 because curl was not configured to fail on HTTP error status. Ctrl+C stopped the process; ss then showed no listener.
- Next verification (NOT RUN): capture sha256sum package-lock.json, run npm ci, compare the lock hash, inspect saved script policy, then rerun build/lint/unit/E2E/coverage and audits. npm ci replaces node_modules from the existing lock and rejects package/lock disagreement instead of repairing it. No manual node_modules deletion or forced audit fix is needed. Stop at the first failing command. The clean tree justifies this repeat of functional validation before checkpoint.

### Phase 03.1 clean-install validation and checkpoint — 2026-12-02

- Verified learner procedure from apps/api: sha256sum package-lock.json; npm ci; sha256sum package-lock.json; npm install-scripts ls; npm pkg get allowScripts. Identical lock hash ae1b4cb3cf418a5078b3147096054dc6980f28a22921e031b03ce45a6b497c03; denied watcher policy retained; no unreviewed scripts. Installation added 534/audited 535 packages. npm ci validates lock agreement and reconstructs dependencies rather than updating the lock.
- After reinstall, build/lint/unit/E2E/coverage commands documented above passed again. Lint 0 warnings/errors; each test run 1 suite/1 test; coverage unchanged. Full npm audit and npm audit --omit=dev each report zero findings. Existing scoped overrides remain temporary, with removal condition recorded above. These results validate this starter, not future application behavior or complete security.
- Final learner checkpoint must review explicit staged paths and run existing pre-commit checks including private-key detection, then whitespace/diff review, conventional commit, push and reviewed PR to main. If hooks fix files, review and restage those corrections before retrying; never bypass the hook. No generated outputs/dependencies or secrets may be staged. Record actual commit/PR only after they exist.
- Starter technical work is validated; publication pending. Next application task after merge verification is minimal liveness, without falsely claiming database readiness or financial/auth features.

### API baseline publication confirmed — 2026-12-02

Learner merged PR #18 (feature commit c172033; merge 9acc6f0) and synchronized main. Independent local Git inspection confirmed clean main/origin/main at 9acc6f0 before these documentation updates. The baseline milestone is complete; Phase 03 overall remains in progress. Earlier pending-publication statements above are historical and superseded by this entry. No staged-hook or formal review result was supplied, so none is inferred. Next lesson is minimal liveness, with dependency readiness kept separate per blueprint; source edits and tests remain unstarted.

### Phase 03.2 — Minimal liveness — 2026-12-03

- `@Get('health/live')` maps GET to a controller method; returning `{ status: 'ok' }` becomes minimal JSON. Liveness answers whether the process responds. It does not query PostgreSQL/Redis or reveal customer/configuration data. Future dependency readiness remains separate.
- Learner verified build, lint (0 warnings/errors), unit (1/1), E2E (2/2 including liveness), and live loopback curl (HTTP 200 JSON, exit 0). Learner confirmed Ctrl+C shutdown; an earlier socket check still showed LISTEN, so final shutdown was user-confirmed.
- `git diff --check` caught trailing whitespace in the new E2E test; learner fixed it and reran successfully. Accidental root package files were removed at user request; latest status shows no untracked files.
- References: https://docs.nestjs.com/controllers ; https://kubernetes.io/docs/concepts/workloads/pods/probes/ . Kubernetes probe wiring comes later.
- Checkpoint pending: stage docs plus `apps/api/src/app.controller.ts` and `apps/api/test/app.e2e-spec.ts`; inspect staged diff, run pre-commit and whitespace checks, then commit/push/PR. No publication claimed.
