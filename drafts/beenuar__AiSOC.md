<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9787 · **Generated:** 2026-12-29T01:00:23.114Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 64 workflows dark on main ("Publish Images", "Grading integrity", "SCIM (live)", +61 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387520 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
- Likely cause: run cancelled

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387350 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
- Job / step: `No run on main passed without doing its work`
- Likely cause: The run was canceled by @beenuar.

### SCIM (live) (`.github/workflows/scim-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387446 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
- Job / step: `SCIM provisions, lists and isolates through the real app`
- Likely cause: The run was canceled by @beenuar.

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387813 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `Web — Lint & Type-check`
- Likely cause: The run was canceled by @beenuar.

### Integration (`.github/workflows/integration.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387357 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `What this change touches`
- Likely cause: The run was canceled by @beenuar.

### Action durability (live) (`.github/workflows/action-durability-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387993 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `One approval, one vendor call, or an honest unknown`
- Likely cause: The run was canceled by @beenuar.

### Upgrade migration consistency (`.github/workflows/upgrade-migrations.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52382815022 — dark (conclusion: `cancelled`), 2026-12-28 20:49 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `Upgrade — image and schema consistency`
- Likely cause: The run was canceled by @beenuar.

### Check OpenAPI schema (`.github/workflows/check-openapi.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52382814902 — dark (conclusion: `cancelled`), 2026-12-28 20:49 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `Verify docs/openapi.yaml is up to date`
- Likely cause: The run was canceled by @beenuar.

### e2e (`.github/workflows/e2e.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52409541861 — dark (conclusion: `cancelled`), 2026-12-28 23:35 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `Buyer journey`
- Likely cause: The run was canceled by @beenuar.

### Tenant Isolation (`.github/workflows/isolation.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387730 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 20:49 UTC (first run of the current streak)
- Job / step: `Route tenant scope (no route lets its caller name the tenant)`
- Likely cause: The run was canceled by @beenuar.

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387733 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Analyze (python)`
- Likely cause: The run was canceled by @beenuar.

### OpenSSF Scorecard (`.github/workflows/scorecard.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387300 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Scorecard analysis`
- Likely cause: The run was canceled by @beenuar.

### Security Audit (`.github/workflows/security-audit.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416388003 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `security-audit`
- Likely cause: The run was canceled by @beenuar.

### Reproducible builds (`.github/workflows/reproducible-builds.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387390 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `API imports on fastapi 0.117.0 (floor)`
- Likely cause: The run was canceled by @beenuar.

### Security (`.github/workflows/security.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387665 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Secret scan (gitleaks)`
- Likely cause: The run was canceled by @beenuar.

### CodeQL alert gate (`.github/workflows/codeql-alert-gate.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387745 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Zero open CodeQL alerts`
- Likely cause: The run was canceled by @beenuar.

### Migration numbering (`.github/workflows/migration-numbering.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387864 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Migrations — No duplicate numbers`
- Likely cause: The run was canceled by @beenuar.

### Live actions (governed) (`.github/workflows/live-actions-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387918 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Governance permits, refuses, and never leaks a refusal to the vendor`
- Likely cause: The run was canceled by @beenuar.

### Retro-hunt (live) (`.github/workflows/retro-hunt-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387454 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `A published indicator sweeps its tenant's recorded data`
- Likely cause: The run was canceled by @beenuar.

### Entitlement enforcement (live) (`.github/workflows/entitlements-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387441 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `An enforced limit refuses, and an unenforced one does not`
- Likely cause: The run was canceled by @beenuar.

### Hunt reports (live) (`.github/workflows/hunt-report-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387726 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `A hunt that found something becomes a cited report`
- Likely cause: The run was canceled by @beenuar.

### Tenant tuning (live) (`.github/workflows/tenant-tuning-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387720 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Tuning written to Postgres changes what the engine fires`
- Likely cause: The run was canceled by @beenuar.

### Kill switch (live) (`.github/workflows/kill-switch-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387464 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `The platform-wide stop can be engaged, and stops closure`
- Likely cause: The run was canceled by @beenuar.

### UEBA (live) (`.github/workflows/ueba-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387700 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `UEBA scores, persists and isolates against a real Postgres`
- Likely cause: The run was canceled by @beenuar.

### Event lake (live) (`.github/workflows/lake-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387705 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `The shipped DDL loads and tenant scoping holds`
- Likely cause: The run was canceled by @beenuar.

### Env namespace (`.github/workflows/env-namespace.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387415 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `No .env backup is tracked, and the next one cannot be added`
- Likely cause: The run was canceled by @beenuar.

### Role-change authority (live) (`.github/workflows/role-change-authority-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387250 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `a tenant cannot be emptied of administrators, and one principal has one answer`
- Likely cause: The run was canceled by @beenuar.

### Access governance (live) (`.github/workflows/access-governance-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387173 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Conditions narrow, elevation expires, workloads authenticate`
- Likely cause: The run was canceled by @beenuar.

### TAXII server (live) (`.github/workflows/taxii-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387227 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `TAXII pages every indicator exactly once, and only this tenant's`
- Likely cause: The run was canceled by @beenuar.

### Offline profile (`.github/workflows/offline-profile.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387145 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Offline profile holds with the internet one hop away`
- Likely cause: The run was canceled by @beenuar.

### Identity authz (live) (`.github/workflows/identity-authz-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387385 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `effective-permissions requires identity:read`
- Likely cause: The run was canceled by @beenuar.

### Connector scheduler (live) (`.github/workflows/connector-scheduler-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387149 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `An enabled connector polls and reaches ingest`
- Likely cause: The run was canceled by @beenuar.

### Encrypted transport profile (`.github/workflows/tls-profile.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387165 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Datastores accept only encrypted, certificate-authenticated connections`
- Likely cause: The run was canceled by @beenuar.

### Case depth (live) (`.github/workflows/case-depth-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387391 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `A merge keeps history, a bulk triage has a preflight, a mean has a denominator`
- Likely cause: The run was canceled by @beenuar.

### Connector tenant scope (live) (`.github/workflows/connector-tenant-scope-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387222 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `resource-config reaches only the caller's own tenant`
- Likely cause: The run was canceled by @beenuar.

### Auth escalation (live) (`.github/workflows/auth-escalation-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387451 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `a scoped key cannot mint a session, and settings:write cannot reach every tenant`
- Likely cause: The run was canceled by @beenuar.

### Audit forgery (live) (`.github/workflows/audit-forgery-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387452 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `A forged token cannot enter the audit chain`
- Likely cause: The run was canceled by @beenuar.

### Golden pipeline (`.github/workflows/golden-pipeline.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387762 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `One real event through the real pipeline`
- Likely cause: The run was canceled by @beenuar.

### Governance + SLOs (`.github/workflows/governance.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387604 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `SLO coverage + governance completeness`
- Likely cause: The run was canceled by @beenuar.

### Alert audit (live) (`.github/workflows/alert-audit-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387643 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `An alert closure, a bootstrap and a page size are all accountable`
- Likely cause: The run was canceled by @beenuar.

### Agent service auth and closure grants (live) (`.github/workflows/agent-auth-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387734 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `A service credential reaches the API and is scoped to one tenant`
- Likely cause: The run was canceled by @beenuar.

### Playbook step credentials (live) (`.github/workflows/playbook-step-credentials-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387670 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `vendor secrets reach only the peer that may have them`
- Likely cause: The run was canceled by @beenuar.

### Security pack (`.github/workflows/security-pack.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387794 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Every security-pack claim points at something real`
- Likely cause: The run was canceled by @beenuar.

### Validate Detection Rules (`.github/workflows/validate-detections.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387766 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Validate & summarise detection rules`
- Likely cause: The run was canceled by @beenuar.

### Scheduler lease (live) (`.github/workflows/scheduler-lease-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387801 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Two replicas cannot both poll every vendor`
- Likely cause: The run was canceled by @beenuar.

### SSO (live) (`.github/workflows/sso-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387872 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `A real Keycloak signs somebody in over SAML`
- Likely cause: The run was canceled by @beenuar.

### Graph (live) (`.github/workflows/graph-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387832 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Tenant scoping holds in the production graph reader`
- Likely cause: The run was canceled by @beenuar.

### Audit retention (live) (`.github/workflows/audit-retention-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387779 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `A retention window removes audit rows and the chain still verifies`
- Likely cause: The run was canceled by @beenuar.

### Upgrade test (`.github/workflows/upgrade-test.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387719 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Cross-major upgrade (v21.0.0 → this tree)`
- Likely cause: The run was canceled by @beenuar.

### Hosted hostname (`.github/workflows/hosted-hostname.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387899 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `No hosted hostname in OSS defaults`
- Likely cause: The run was canceled by @beenuar.

### Attribution (`.github/workflows/attribution.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387998 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `No tool attribution`
- Likely cause: The run was canceled by @beenuar.

### Lake query jobs (live) (`.github/workflows/lake-query-jobs-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387835 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `One replica claims a cold scan, and a finished job stays finished`
- Likely cause: The run was canceled by @beenuar.

### Changelog frozen sections (`.github/workflows/changelog-frozen.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387988 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Released changelog sections match their tags`
- Likely cause: The run was canceled by @beenuar.

### Competitor naming (`.github/workflows/competitor-names.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387740 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `No competitor product named`
- Likely cause: The run was canceled by @beenuar.

### Console MFA (live) (`.github/workflows/mfa-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387882 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `A password alone does not complete a console sign-in`
- Likely cause: The run was canceled by @beenuar.

### Session lifecycle (live) (`.github/workflows/session-lifecycle-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387803 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `a password reset ends existing sessions, and one TOTP code opens one session`
- Likely cause: The run was canceled by @beenuar.

### Tenant Isolation (live containers) (`.github/workflows/isolation-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387913 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Cross-store isolation (Neo4j + Redis + ClickHouse + Kafka)`
- Likely cause: The run was canceled by @beenuar.

### AI estate (live) (`.github/workflows/ai-estate-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387818 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `The observed AI estate survives a real database`
- Likely cause: The run was canceled by @beenuar.

### Playbook pause + ledger (live) (`.github/workflows/playbook-pause-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387118 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Playbook pause, ledger and evidence bundles against real Postgres`
- Likely cause: The run was canceled by @beenuar.

### Container egress (`.github/workflows/container-egress.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416387144 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `A running container makes no outbound call`
- Likely cause: The run was canceled by @beenuar.

### README · onramp gates (`.github/workflows/readme-gates.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52409542386 — dark (conclusion: `cancelled`), 2026-12-28 23:35 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Published on-ramp · registry install (macos-latest)`
- Likely cause: The run was canceled by @beenuar.

### Link check (`.github/workflows/link-check.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52409541334 — dark (conclusion: `cancelled`), 2026-12-28 23:35 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Docs tree · links (observe)`
- Likely cause: The run was canceled by @beenuar.

### Comment paths (`.github/workflows/comment-paths.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52409541937 — dark (conclusion: `cancelled`), 2026-12-28 23:35 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Comment paths · repo paths in comments must exist`
- Likely cause: The run was canceled by @beenuar.

### Compose Smoke (`.github/workflows/compose-smoke.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52416386998 — dark (conclusion: `cancelled`), 2026-12-29 00:23 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `docker compose up — full stack`
- Likely cause: The run was canceled by @beenuar.

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
