<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9811 · **Generated:** 2026-12-29T06:46:10.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 9 workflows dark on main ("Grading integrity", "CI", "Integration", +6 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52435363716 — dark (conclusion: `failure`), 2026-12-29 02:44 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
- Job / step: `No run on main ended cancelled` → `Ask the Actions API what actually ran`
- Likely cause: the cancellation is correct, record it in that gate's EXCEPTIONS with the

<details><summary>End of the job log</summary>

```
Find out why it was cancelled. If a concurrency group did it,
scripts/check_workflow_concurrency.py explains the shape and the fix. If
the cancellation is correct, record it in that gate's EXCEPTIONS with the
reason and what is lost.
Re-run it rather than excusing it, and do so now: the window above is the
whole of what this gate can see, so once the run ages out of it this
report goes green with nothing fixed.
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52429054018 — dark (conclusion: `cancelled`), 2026-12-29 01:56 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `SDK — TypeScript (vitest)`
- Likely cause: The run was canceled by @beenuar.

### Integration (`.github/workflows/integration.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52429054031 — dark (conclusion: `cancelled`), 2026-12-29 01:56 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `What this change touches`
- Likely cause: The run was canceled by @beenuar.

### Upgrade migration consistency (`.github/workflows/upgrade-migrations.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52421625598 — dark (conclusion: `cancelled`), 2026-12-29 01:01 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `Upgrade — image and schema consistency`
- Likely cause: The run was canceled by @beenuar.

### Check OpenAPI schema (`.github/workflows/check-openapi.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52421626037 — dark (conclusion: `cancelled`), 2026-12-29 01:01 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `Verify docs/openapi.yaml is up to date`
- Likely cause: The run was canceled by @beenuar.

### Security Audit (`.github/workflows/security-audit.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52435363750 — dark (conclusion: `failure`), 2026-12-29 02:44 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `security-audit` → `Enforce staged policy`
- Likely cause: High/critical dependency vulnerabilities found — see annotations above

<details><summary>End of the job log</summary>

```
devDependencies:
+ @types/node 26.6.12
+ prettier 3.10.2
+ tsx 4.23.15
+ turbo 2.11.13
+ typescript 6.0.3
Done in 13.2s
##[error]pnpm high: GHSA-9qhm-wq3j-j774 in node-forge
```

</details>

### Security (`.github/workflows/security.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52435363816 — dark (conclusion: `failure`), 2026-12-29 02:44 UTC
- Dark since: 2026-12-28 23:35 UTC (first run of the current streak)
- Job / step: `Trivy filesystem` → `Scan filesystem for fixable HIGH/CRITICAL`
- Likely cause: └────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

<details><summary>End of the job log</summary>

```
│            │                 │          │        │                   │               │ Transport ...                                                │
│            │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-159117                  │
│            ├─────────────────┤          │        │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│            │ CVE-2026-161164 │          │        │                   │ 1.4.6         │ Forge, also called node-forge, is a native implementation of │
│            │                 │          │        │                   │               │ Transport ...                                                │
│            │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-161164                  │
└────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
##[error]Process completed with exit code 1.
```

</details>

### Infrastructure CI (`.github/workflows/terraform-ci.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52429053938 — dark (conclusion: `cancelled`), 2026-12-29 01:56 UTC
- Dark since: 2026-12-29 01:56 UTC (first run of the current streak)
- Job / step: `Helm chart renders`
- Likely cause: The run was canceled by @beenuar.

### Helm (`.github/workflows/helm.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52429053889 — dark (conclusion: `cancelled`), 2026-12-29 01:56 UTC
- Dark since: 2026-12-29 01:56 UTC (first run of the current streak)
- Job / step: `Helm — the chart's version names one chart only`
- Likely cause: The run was canceled by @beenuar.

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
