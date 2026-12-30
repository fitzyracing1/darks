<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9929 · **Generated:** 2026-12-30T12:38:18.117Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("Grading integrity", "CodeQL", "Security Audit", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52738333536 — dark (conclusion: `failure`), 2026-12-30 11:14 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
- Job / step: `No run on main passed without doing its work` → `Ask the Actions API what each required check actually executed`
- Likely cause: FAIL: could not read runs for attribution.yml: HTTP Error 403: Forbidden

<details><summary>End of the job log</summary>

```
branch           main
required checks  31 from .github/required-checks.json
enforced from    2026-09-29T12:00:00+00:00
protection       NOT VERIFIED — this token cannot read branch protection
                 (`administration: read`, which GITHUB_TOKEN cannot be granted).
                 The 31 context(s) graded below come from .github/required-checks.json alone.
FAIL: could not read runs for attribution.yml: HTTP Error 403: Forbidden
##[error]Process completed with exit code 2.
```

</details>

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52738333545 — dark (conclusion: `failure`), 2026-12-30 11:14 UTC
- Dark since: 2026-12-30 11:06 UTC (first run of the current streak)
- Job / step: `Analyze (go)` → `Perform CodeQL Analysis`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 9C00:358D5E:17D948C:45BBB5B:6B34F156 and timestamp 2026-12-30 11:56:06 UTC. For more on scraping GitHub and how it may affe

<details><summary>End of the job log</summary>

```
Processed diagnostic messages (removed 0 due to limits, created 0 summary diagnostics for status page).
Interpreted diagnostic messages (35ms).
Exporting results to SARIF...
Exported results to SARIF (386ms).
CodeQL scanned 114 out of 195 Go files and 1 out of 1 HTML files in this invocation. Check the status page for overall coverage information: https://github.com/beenuar/AiSOC/security/code-scanning/tools/CodeQL/status/
Post-processing sarif files: ["/home/runner/work/AiSOC/results/go.sarif"]
Adding fingerprints to SARIF file. See https://docs.github.com/en/code-security/reference/code-scanning/sarif-support-for-code-scanning#data-for-preventing-duplicated-alerts for more information.
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 9C00:358D5E:17D948C:45BBB5B:6B34F156 and timestamp 2026-12-30 11:56:06 UTC. For more on scrap…
```

</details>

### Security Audit (`.github/workflows/security-audit.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52738333432 — dark (conclusion: `failure`), 2026-12-30 11:14 UTC
- Dark since: 2026-12-30 11:06 UTC (first run of the current streak)
- Job / step: `security-audit` → `Enforce staged policy`
- Likely cause: High/critical dependency vulnerabilities found — see annotations above

<details><summary>End of the job log</summary>

```
devDependencies:
+ @types/node 26.6.12
+ prettier 3.10.3
+ tsx 4.23.16
+ turbo 2.11.13
+ typescript 6.0.3
Done in 7s
##[error]pnpm high: GHSA-8hjf-fpv2-qp3w in html-minifier-terser
```

</details>

### Security (`.github/workflows/security.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52738333667 — dark (conclusion: `failure`), 2026-12-30 11:14 UTC
- Dark since: 2026-12-30 11:06 UTC (first run of the current streak)
- Job / step: `Trivy filesystem` → `Scan filesystem for fixable HIGH/CRITICAL`
- Likely cause: └─────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────┘

<details><summary>End of the job log</summary>

```
Total: 1 (HIGH: 0, CRITICAL: 1)
┌─────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────┐
│ Library │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                        Title                         │
├─────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────┤
│ pyarrow │ CVE-2026-111497 │ CRITICAL │ fixed  │ 24.0.0            │ 26.0.1        │ brotli: Out-of-Bounds Write in Google Brotli Decoder │
│         │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-111497          │
└─────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────┘
##[error]Process completed with exit code 1.
```

</details>

### CodeQL alert gate (`.github/workflows/codeql-alert-gate.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52738333481 — dark (conclusion: `failure`), 2026-12-30 11:14 UTC
- Dark since: 2026-12-30 11:06 UTC (first run of the current streak)
- Job / step: `Zero open CodeQL alerts` → `Gate — main`
- Likely cause: FAIL — 1 finding(s):

<details><summary>End of the job log</summary>

```
codeql-action    consistent @536ab0cf61cdc964bbc218ac93b5274e7c297b2c
triggers         push:['main']  pull_request:yes
  analysed       nothing
open CodeQL alerts   0 (every severity, `note` included)
dismissed        72 — audited accepted risk, not gated here
FAIL — 1 finding(s):
  [no-analysis] no CodeQL analysis found for this ref for commit e41cbd17 — zero alerts here means nothing was scanned, not that nothing was found
##[error]Process completed with exit code 1.
```

</details>

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52738333547 — dark (conclusion: `failure`), 2026-12-30 11:14 UTC
- Dark since: 2026-12-30 11:14 UTC (first run of the current streak)
- Job / step: `web (amd64)` → `Run docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 9420:1C9D46:2F6303:4A36A3:6B34EF1F and timestamp 2026-12-30 11:46:39 UTC. For more on scraping GitHub and how it may affect

<details><summary>End of the job log</summary>

```
  "name": "builder-8d0b6e89-2a52-4b8c-8632-3f4799238e6b",
  "driver": "docker-container",
  "lastActivity": "2026-12-30T11:46:30.000Z"
}
builder-8d0b6e89-2a52-4b8c-8632-3f4799238e6b0: v0.35.2
Logging into ghcr.io...
Login Succeeded!
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 9420:1C9D46:2F6303:4A36A3:6B34EF1F and timestamp 2026-12-30 11:46:39 UTC. For more on scrapin…
```

</details>

### OpenSSF Scorecard (`.github/workflows/scorecard.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52738333526 — dark (conclusion: `failure`), 2026-12-30 11:14 UTC
- Dark since: 2026-12-30 11:14 UTC (first run of the current streak)
- Job / step: `Scorecard analysis` → `Run analysis`
- Likely cause: 2026/12/30 12:06:11 scorecard had an error: repo unreachable: GET https://api.github.com/repos/beenuar/AiSOC: 401 Bad credentials []

<details><summary>End of the job log</summary>

```
  Event name: push
  Fork repository: false
  Private repository: false
  Publication enabled: true
  Default branch: main
time="2026-12-30T11:53:00Z" level=info msg="Rate limit exceeded. Waiting 13m10.124426074s to retry..."
time="2026-12-30T12:06:11Z" level=info msg="Rate limit exceeded. Retrying..."
2026/12/30 12:06:11 scorecard had an error: repo unreachable: GET https://api.github.com/repos/beenuar/AiSOC: 401 Bad credentials []
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
