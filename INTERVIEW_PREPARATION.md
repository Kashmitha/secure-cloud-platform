# SecureCloud Enterprise — Interview Preparation

> **Purpose:** Small, accurate interview questions and answers accumulated as you complete each section. Add **1–3 questions per completed section**, not a huge question dump. Include the reason behind the answer and a short example from this project once verified.
>
> **Status:** Phase 00 completed on 2026-10-26, with workspace evidence and Git workflow Q&As below. Interview mastery is not assumed. Phase 01.1 introductory access questions learned and verified on 2026-10-27; checkpoint merged via PR #4. Phase 01.2 introductory failure-handling question reviewed; checkpoint merged via PR #5. Phase 01.3 missing-login question reviewed on 2026-10-28; checkpoint merged via PR #6. Phase 01.4 expiry question reviewed on 2026-10-31; checkpoint merged via PR #7. Phase 01.5 atomicity question reviewed on 2026-10-31; checkpoint merged via PR #8. Phase 01.6 rejection-rule question reviewed on 2026-10-31; checkpoint merged via PR #9. Phase 01.7 same-key retry question reviewed on 2026-11-02; checkpoint merge via PR #10 verified in local Git history. Phase 01.8 competing-transfer question reviewed on 2026-11-02; PR #11 merge locally verified. Phase 01.9 notification-failure outcome reviewed on 2026-11-02; PR #12 merge locally verified. Consolidated Phase 01 design approved and published through PR #13; merge a3ad424 locally verified 2026-11-12.

## How to study

**2026-11-12 update:** Consolidated remaining Phase 01 design reviewed, approved and published through PR #13; merge a3ad424 locally verified. Reference answers below do not assert independently demonstrated implementation mastery.

1. Answer aloud **before** reading the sample answer.
2. Explain a practical example from your repository once that phase is complete.
3. Be able to demonstrate the related command, configuration or validation.
4. If you cannot explain a tradeoff or failure case, revisit `ENGINEERING_GUIDE.md`.
5. After each completed section, add 1–3 concise Q&As and label them by phase/section.

## Phase 01 consolidated design — approved 2026-11-12; reference answers

**Q1. Why save notification intent in the transfer transaction?**

**A:** It closes the crash window between committing a transfer and publishing its notification. A worker can recover pending delivery without repeating the transfer. Consumers still need duplicate handling; an outbox does not promise exactly-once external delivery.

**Q2. Why separate liveness and readiness?**

**A:** A process can respond while its database is unavailable. Marking it unready stops unsuitable traffic; restarting healthy processes does not repair the database. Redis-outage tolerance requires durable notification recovery to be implemented and tested.

**Q3. Does deployment permission grant balance-editing permission?**

**A:** No. Deployment and business permissions are separate. Business administrators also cannot arbitrarily edit balances. Privileged database/recovery access requires separate restrictions and auditing. Runtime enforcement remains unimplemented.

## Phase 00 — Development environment and Git (starter)

**Q1. Why use WSL2 Ubuntu instead of developing the entire cloud-native platform only in Windows folders?**

**A:** WSL2 provides a Linux environment aligned with common containers, Kubernetes tooling and server operations. Keeping active repositories in the Linux filesystem reduces cross-filesystem friction. VS Code can edit the same Linux files through its WSL integration. Windows itself is still a valid host; the key is consistent execution and a single authoritative working copy.
**Project example:** repository paths and Linux Git were checked in WSL; learner confirmed the VS Code WSL: Ubuntu indicator on 2026-10-26.

**Q2. What is the difference between a Git commit, a branch and a pull request?**

**A:** A commit is a recorded snapshot of changes, a branch is a movable reference to a sequence of commits, and a pull request proposes integrating one branch into another with review and automated checks. For this project, a phase task should normally happen on a feature branch and be merged only after validation.

## Future section entries (add only after learning/verification)

Use this compact format:

```markdown
### Phase NN, Section NN.N — Topic (learned YYYY-MM-DD)
**Q1. [Concept, design or tradeoff question]?**
**A:** [Accurate 2–5 sentence answer.]
**Project example:** [Exact file, command, diagram or test demonstrated.]

**Q2. [Failure, security or troubleshooting question]?**
**A:** [Concise root-cause/mitigation answer.]
**Project example:** [Actual failure/validation evidence.]
```

### Suggested question themes by phase

| Phase | Interview themes to cover once implemented |
|---|---|
| 01 | Trust boundaries, threat modeling, functional vs non-functional requirements |
| 02 | Linux permissions, DNS/TLS, Git branch policies, pre-commit tradeoffs |
| 03 | Database transactions/idempotency, Redis persistence, API authorization |
| 04 | Multi-stage builds, image attack surface, BuildKit cache/secrets |
| 05 | Terraform state and drift, IAM least privilege, VPC routing, Ansible idempotence |
| 06 | Deployments vs StatefulSets, probes, Services, RBAC, debugging CrashLoopBackOff |
| 07 | Helm templates, values, releases, rollback |
| 08 | PR checks, OIDC CI credentials, Jenkins vs GitHub Actions, minutes optimization |
| 09 | EKS vs local Kubernetes, ECR image permissions, AWS workload identity |
| 10 | GitOps reconciliation, drift and rollback |
| 11 | Ingress vs Gateway API, TLS termination, load balancer placement |
| 12 | OIDC claims vs authorization, secret rotation, ESO failure modes |
| 13 | SAST/SCA/IaC scans, admission policies, false positives |
| 14 | SBOM, signing vs scanning, provenance, tampered artifact rejection |
| 15 | Metrics vs logs vs traces, cardinality, SLO/alerts |
| 16 | HPA vs PDB, RPO/RTO, restore testing |
| 17 | Architecture tradeoffs, cost, incident stories, engineering evidence |

**Rule:** Do not generate all future answers in advance. Update this file section by section as actual knowledge and evidence accumulate.

## Phase 00 — Git baseline workflow (COMPLETED 2026-10-26)

**Q1. What is the difference between staging, committing, and pushing?**

**A:** Staging selects the content for the next commit. A commit records that selected snapshot locally. Pushing publishes commits to a remote; uncommitted working-tree edits are not uploaded.
**Project example:** eight documentation paths were staged and checked, committed as 1ac55f2, then pushed to origin/codex/p00-project-realignment. Later progress-note edits stayed local until separately recorded.

**Q2. Does merging a pull request automatically update the local main branch?**

**A:** No. GitHub updates the remote branch. After preserving local edits, switch to local main and pull; --ff-only refuses a divergent history instead of silently creating another merge. A clean status does not alone prove the branch is up to date without suitable remote verification.
**Project example:** PR #2 merged as c3c2474; learner synchronized local main. The reviewed checkpoint record f929c74 then merged through PR #3 as 2cb63f9; learner again pulled --ff-only and verified a clean synchronized main.

**Q3. Why use stash apply instead of stash pop during a careful handover?**

**A:** apply restores saved changes while retaining the stash as a backup. pop removes the stash after successful application. Keeping the backup until restoration and commit are verified makes recovery easier; neither action replaces review for conflicts or sensitive data.
**Project example:** phase00-checkpoint-notes preserved PROJECT_PROGRESS.md during main synchronization and remained in stash@{0} after notes were restored onto codex/p00-checkpoint-record.

## Phase 01.1 — Ownership and role separation (LEARNED 2026-10-27; checkpoint merged via PR #4)

**Q1. Does logging in authorize access to every customer account?**

**A:** No. Authentication establishes identity; authorization checks whether that identity may perform an action on a particular resource. A customer must not read or modify another customer's private account just because they are logged in.
**Project example:** the learner explained cross-customer privacy and unauthorized-change risks. API checks are planned, not implemented or tested.

**Q2. Why separate deployment permission from business permissions?**

**A:** Releasing software and performing account actions are different responsibilities. Grant only the permissions needed for each task; releasing a login fix does not require an application role that edits balances. Deployment remains powerful, so reviewed releases and restricted, audited privileged access are also needed.
**Project example:** the learner correctly selected deployment permission without balance-editing permission for a login bug fix. This verifies introductory understanding, not a deployed control.

## Phase 01.2 — Unavailable data versus a valid zero (LEARNED 2026-10-27; checkpoint merged via PR #5)

**Q1. Why must a failed account read not default to a successful zero balance?**

**A:** An unavailable database means the balance is unknown. Zero is a possible valid stored value, but substituting it after a read failure invents financial information. For this project's current acceptance draft, return a controlled error without account data or internal database details.
**Project example:** the learner recognized that no balance data should be returned during database unavailability; the mentor clarified that not every account necessarily has a nonzero balance. This was a scenario review, not an executed API test.

## Phase 01.3 — Account identifiers are not authentication (LEARNED 2026-10-28; checkpoint merged via PR #6)

**Q1. Is knowing an account ID sufficient to read its private balance?**

**A:** No. The ID selects a record; it does not establish the requester's identity or authorize access. The API must reject unauthenticated private-account requests without returning private data, even if the website normally redirects users to login. Authenticated requests still require ownership/permission checks.
**Project example:** the learner correctly rejected balance disclosure based on account-ID knowledge and identified privacy/fraud risks. AC-AUTH-01 is a proposed requirement, not implemented authentication or an executed security test.

## Phase 01.4 — Expired authentication proof (LEARNED 2026-10-31; checkpoint merged via PR #7)

**Q1. Does account ownership or a past login make expired authentication proof acceptable?**

**A:** No. The API must reject a protected request whose only proof is expired, without returning private data. Ownership is an authorization condition and does not replace current valid authentication. An approved refresh/sign-in flow may obtain fresh valid proof for a later request; it does not make the expired proof valid.
**Project example:** the learner correctly denied balance/personal-data access and identified the risk of accepting reused expired proof. AC-AUTH-02 specifies expired/invalid-proof rejection; these are design scenarios, not implemented controls or executed tests.

## Phase 01.5 — Atomic simulated transfers (LEARNED 2026-10-31; checkpoint merged via PR #8)

**Q1. What must happen if a transfer's credit fails before the transaction commits?**

**A:** Roll back the operation so neither balance change remains committed. Atomicity means the grouped writes take effect together or not at all. A successful commit saves both changes; a failed-before-commit operation must not be reported as a completed transfer. This does not imply that a lost response after commit means rollback.
**Project example:** with A=100/B=40 and transfer 25, the learner correctly identified successful A=75/B=65 and failed-before-commit A=100/B=40 after resolving a partial-write misconception. AC-TRANSFER-01 is a proposed requirement; no database/API test has run.

## Phase 01.6 — Invalid amount versus insufficient funds (REVIEWED 2026-10-31; checkpoint merged via PR #9)

**Q1. Under the proposed no-overdraft rule, why reject a transfer of 80 or -10 when the source holds 50?**

**A:** 80 exceeds available funds; -10 violates the positive-amount rule. Either rejection must leave both balances unchanged and create no completed transfer. Zero completed transfers does not mean account balances become zero. Validation must run at the API, not only in browser controls.
**Project example:** learner correctly explained the two rejection reasons and stated 0 transfers; mentor clarified unchanged A=50/B=20. These are proposed AC-TRANSFER-02 scenarios, not executed API/database tests.

## Phase 01.7 — Safe retries after a lost response (REVIEWED 2026-11-02; PR #10 merge locally verified)

**Q1. Should an identical same-key retry repeat a transfer that already committed?**

**A:** No. A lost response does not prove rollback. For the same authorized caller, request key and transfer details, return the retained existing result without another debit/credit or completed transfer. A request key identifies the operation; it does not replace authentication or authorization. Replay retention and concurrent requests still need a defined design.
**Project example:** learner correctly answered A=75/B=65 and one completed transfer after retrying a committed transfer of 25 from starting A=100/B=40. AC-TRANSFER-03 remains a proposed requirement with no executed API/database tests.

## Phase 01.8 — Concurrent requests sharing funds (REVIEWED 2026-11-02; PR #11 merge locally verified)

**Q1. Can two distinct concurrent requests each spend 80 from a source holding 100?**

**A:** Not both under the proposed no-overdraft rule with no other activity. Once one commits, only 20 remains, so the other cannot commit an 80-unit spend. Two stale reads of 100 do not authorize spending 160. Atomicity protects one transfer's grouped changes; concurrency protection coordinates different transfers. Different idempotency keys do not replace funds checks.
**Project example:** learner correctly answered that the second request cannot succeed and A remains 20. AC-TRANSFER-04 is a proposed requirement, not an implemented database strategy or executed API/concurrency test.

## Phase 01.9 — Committed transfer versus failed notification (REVIEWED 2026-11-02; PR #12 merge locally verified)

**Q1. Should notification failure repeat or undo an already committed transfer?**

**A:** No. Keep the committed balances and durable transfer/audit evidence. Track delivery as pending/failed and retry notification work for that existing transfer; do not debit/credit again or claim successful delivery. A business reversal would require a separate authorized operation. Reliable delivery handoff, recovery and deduplication still need design and tests.
**Project example:** learner correctly identified A=75/B=65 after a committed transfer of 25 from A=100/B=40, and selected notification-only retry. These are proposed AC-AUDIT-01/AC-NOTIFY-01 scenarios, not executed API/database/delivery tests.

## Phase 02.1 — Bash tool discovery and failure handling (local tests verified 2026-11-13; PRs #14/#15 merged; mode fix verified 2026-11-14)

**Q1. Why return nonzero when a required tool is missing?**

**A:** Automation needs a machine-readable failure signal as well as a useful message. The script returns 0 when all requested tools are found, and explicitly returns 1 with an error when discovery fails. Finding an executable does not prove its service is healthy.
**Project example:** learner demonstrated git/python3 success with exit 0 and securecloud_missing_tool_123 failure with exit 1; saved script and syntax inspected.

**Q2. Why quote "$tool" and "$@"?**

**A:** Quoting preserves each argument as one value instead of allowing word splitting and wildcard expansion. "$@" preserves the separate arguments supplied to the script. Names are passed to command discovery without eval or execution of those tools.
**Project example:** reviewed loop uses git, python3 and quoted optional arguments; tests demonstrated the optional missing-tool path. Space/wildcard argument cases were not separately exercised.

**Q3. Why can bash script.sh work when ./script.sh cannot?**

**A:** Explicit Bash invocation reads the file as input. Direct execution requires execute permission and a valid interpreter line. Adding owner execute with chmod u+x is sufficient here; granting permissions to every user is unnecessary.
**Project example:** learner changed mode from 0644 to 0744 and demonstrated both direct success (0) and missing-tool failure (1); resulting mode independently inspected. Git later records executable status, not all Unix permission bits.

## Phase 02.2 — Python JSON reporting (local tests verified 2026-11-13; PRs #14/#15 merged; mode fix verified 2026-11-14)

**Q1. Why output JSON instead of only readable messages?**

**A:** Another program can parse named fields without depending on message wording. The dictionary becomes JSON paths for found executables and null for missing ones. JSON alone does not indicate success: the exit code still signals failure.
**Project example:** learner's extra securecloud_missing_tool_123 field was null and exit status was 1; normal Git/Python fields contained paths with exit 0.

**Q2. Does shutil.which run the command it finds?**

**A:** No. It discovers an executable path or returns None. This is useful for a safe prerequisite report, but does not prove the tool's version, service readiness or credentials. Python None serializes as JSON null.
**Project example:** reviewed report-environment.py uses standard-library discovery and serialization only; no subprocess or shell execution.

**Publication correction — 2026-11-14:** PR #14 stored the Bash file as 100644 even though chmod and direct execution previously worked locally. This repository has core.filemode=false. Filesystem permission and Git index mode are separate evidence: explicitly stage execute status with git update-index --chmod=+x, verify index/tree mode 100755, and test the working file. Resolved through PR #15: committed mode 100755 with unchanged content, merge 3a90475 and working execute permission independently verified. No fresh-clone test performed.

## Phase 02.3 — Networking fundamentals (exercises verified through 2026-11-21; published through PR #16, merge be5ba1f verified)

**Q1. Does resolving a hostname prove its API is healthy?**

**A:** No. It shows the system can obtain an address, potentially using DNS, caches or local sources. Connection establishment, TLS validation and the HTTP/application response are separate checks.
**Project example:** learner getent lookup of example.com returned address rows/0; reserved securecloud-test.invalid returned no rows/2. No HTTP/TLS success inferred from these results.

**Q2. What is the difference between HTTP 200 and curl exit 0?**

**A:** HTTP 200 is the server's successful HTTP response status. Exit 0 reports that curl completed its requested transfer successfully. By default, curl can finish a transfer with exit 0 even when the HTTP status is 4xx/5xx; automation must inspect status or deliberately use an HTTP-failure policy such as --fail.
**Project example:** learner HTTPS HEAD to example.com returned both HTTP/1.1 200 OK and exit 0 on 2026-11-21. No HTTP-error drill has run yet.

**Q3. Why is rejecting an expired certificate a successful security test?**

**A:** Reachability alone does not establish a valid server identity. The TLS client must reject a certificate that fails validation rather than continue insecurely. Diagnose the reported reason and repair the server/trust configuration appropriately; do not add --insecure just to obtain a response.
**Project example:** learner expired.badssl.com request failed with curl 60 and certificate has expired; earlier loopback connection failure returned 7 instead. This demonstrates the expiry case, not every possible TLS failure.

## Phase 02.4 — Pre-commit developer checks (validated 2026-11-22; PR #17 merged; automatic hook invocation observed on later empty-index attempt)

**Q1. Does committing .pre-commit-config.yaml install hooks for every clone?**

**A:** No. The configuration is shared, but each clone must install the tool and run pre-commit install. The generated .git/hooks/pre-commit and ignored .venv are local. Later CI can apply the shared policy independently.
**Project example:** version 4.7.0 and the generated hook were inspected; config uses six hooks from v6.0.0. A later empty-index git commit automatically invoked the hook and skipped all checks; prior full-file manual runs validated their behavior. This does not prove original 33f99c4 hook execution.

**Q2. Why did a hook return 1 after fixing the file?**

**A:** It detected a defect and changed content, so the developer must review the fix and update staged content before committing. Rerunning against the corrected file should pass.
**Project example:** learner trailing-space fixture produced Failed/fixed/1, then Passed/0; fixture removed after the test.

**Q3. Can local hooks replace CI or comprehensive secret scanning?**

**A:** No. Hooks run locally and can be bypassed or left uninstalled. CI supplies independent checks, while dedicated security scanners provide broader coverage. A passing private-key hook does not prove every kind of secret is absent.
**Project example:** manual baseline and whitespace rejection were demonstrated; CI and exhaustive security-negative tests remain unimplemented.

## Phase 03.1 — NestJS API starter validation (2026-12-02; PR #18 merged at 9acc6f0)

**Q1. How does a request reach the NestJS service?**

**A:** Bootstrap creates the application from AppModule; the module wires controllers and providers. The controller maps the route and delegates to an injected service.
**Project example:** GET / reaches AppController.getHello(), then AppService.getHello(), returning Hello World!. The live compiled server returned HTTP 200 on loopback.

**Q2. What does npm ci add beyond a successful npm install?**

**A:** It reconstructs dependencies from the lockfile and rejects package/lock disagreement. A successful build and tests afterward provide evidence that the locked installation works in the verified environment.
**Project example:** the lock SHA-256 stayed unchanged across npm ci; build, lint, unit/E2E and coverage passed afterward. This does not guarantee identical behavior on every OS.

**Q3. Does a clean npm audit authorize dependency install scripts?**

**A:** No. Advisory scanning and permission to execute lifecycle code are separate controls. Review the script and its necessity independently.
**Project example:** full/runtime audits reported zero findings while the watcher source-build script was explicitly denied; the starter still built and tested successfully using installed platform packages. Watch mode remains untested.

## Phase 03.2 — Minimal API liveness (2026-12-03; checkpoint pending)

**Q1. What does liveness tell an orchestrator?**

**A:** It reports whether the application process can respond. Keep downstream checks in readiness so a database outage does not cause unnecessary process restarts.
**Project example:** `GET /health/live` returns only `{"status":"ok"}` with HTTP 200; PostgreSQL/Redis readiness is not implemented yet.
