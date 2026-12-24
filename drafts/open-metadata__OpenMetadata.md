<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16169 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("ci-nightly", "SSO Login Nightly", "UI Coverage Trend")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/51479887285 — dark (conclusion: `failure`), 2026-12-24 01:10 UTC
- Dark since: 2026-12-24 01:10 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### SSO Login Nightly (`.github/workflows/playwright-sso-login-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/51496727229 — dark (conclusion: `failure`), 2026-12-24 03:02 UTC
- Dark since: 2026-12-24 03:02 UTC (first run of the current streak)
- Job / step: `sso-login (keycloak-oidc-public, KEYCLOAK_OIDC, --grep @keycloak-oidc-public, keycloak)` → `Run SSO Scenarios`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
    playwright/output/test-results/Auth-SsoScenarios-SSO-Keyc-338e7--one-silent-re-auth-no-loop-sso-auth/trace.zip
    U***ge:
        npx playwright show-trace playwright/output/test-results/Auth-SsoScenarios-SSO-Keyc-338e7--one-silent-re-auth-no-loop-sso-auth/trace.zip
    ────────────────────────────────────────────────────────────────────────────────────────────────
  1 failed
    [sso-auth] › playwright/e2e/Auth/SsoScenarios.spec.ts:862:9 › SSO / Keycloak OIDC (public) [keycloak-oidc-public] › dead IdP session signs out after one silent re-auth, no loop @keycloak-oidc-public @sso-matrix @sso
  10 passed (1.2m)
##[error]1 failed
```

</details>

### UI Coverage Trend (`.github/workflows/ui-coverage-trend.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/51506576219 — dark (conclusion: `failure`), 2026-12-24 04:09 UTC
- Dark since: 2026-12-24 04:09 UTC (first run of the current streak)
- Job / step: `UI coverage trend` → `Fail if Jest failed`
- Likely cause: Jest failed on main; the coverage above includes the failing run.

<details><summary>End of the job log</summary>

```
      153 |
      154 |   it('still toasts other most active users failures', async () => {
      at Object.toHaveBeenCalled (src/components/DataInsight/DataInsightSummary.test.tsx:151:32)
Test Suites: 1 failed, 2364 passed, 2365 total
Tests:       1 failed, 81405 passed, 81406 total
Snapshots:   0 total
Time:        871.645 s
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
