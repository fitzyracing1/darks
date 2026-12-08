<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 22158 · **Generated:** 2026-12-08T00:53:55.442Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Android (`.github/workflows/android.yml`): [issue #2736](https://github.com/anefzaoui/misterdownloadmanager/issues/2736) "Bugs: Android", [issue #2743](https://github.com/anefzaoui/misterdownloadmanager/issues/2743) "Ideas: Android"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI", "CodeQL", "Website", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47943263522 — dark (conclusion: `cancelled`), 2026-12-07 23:19 UTC
- Dark since: 2026-12-06 16:36 UTC (first run of the current streak)
- Likely cause: run cancelled

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47943267726 — dark (conclusion: `failure`), 2026-12-07 23:19 UTC
- Dark since: 2026-12-07 18:12 UTC (first run of the current streak)
- Job / step: `rust` → `Run github/codeql-action/analyze@1bd86f2fdb4b86187fa4059f16f31a3202acc9ea`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 5480:173741:100F5BB:2DB3562:6B174986 and timestamp 2026-12-08 00:04:22 UTC. For more on scraping GitHub and how it may affe

<details><summary>End of the job log</summary>

```
Analysis produced the following metric data:
|                            Metric                            | Value |
+--------------------------------------------------------------+-------+
| Total number of Rust files that were extracted without error |   383 |
| Total number of Rust files that were extracted with errors   |     4 |
Post-processing sarif files: ["/home/runner/work/misterdownloadmanager/results/rust.sarif"]
Adding fingerprints to SARIF file. See https://docs.github.com/en/code-security/reference/code-scanning/sarif-support-for-code-scanning#data-for-preventing-duplicated-alerts for more information.
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 5480:173741:100F5BB:2DB3562:6B174986 and timestamp 2026-12-08 00:04:22 UTC. For more on scrap…
```

</details>

### Website (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47943263510 — dark (conclusion: `failure`), 2026-12-07 23:19 UTC
- Dark since: 2026-12-07 23:19 UTC (first run of the current streak)
- Job / step: `deploy` → `Run actions/deploy-pages@d6db90164ac5ed86f2b6aed7e0febac5b3c0c03e`
- Likely cause: Error: Failed to create deployment (status: 403) with build version 4a3b2dfa738b2f4f067b4ff91da44cbeda8404a9. Request ID B880:2D9A:FB9A81:2CB2D9C:6B174692 Ensure GITHUB_TOKEN has permission "pages: write".

<details><summary>End of the job log</summary>

```
Found 1 artifact(s)
Creating Pages deployment with payload:
{
	"artifact_id": 16116061478,
	"pages_build_version": "4a3b2dfa738b2f4f067b4ff91da44cbeda8404a9",
	"oidc_token": "***"
}
##[error]Creating Pages deployment failed
```

</details>

### Scorecard (`.github/workflows/scorecard.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47943267409 — dark (conclusion: `failure`), 2026-12-07 23:19 UTC
- Dark since: 2026-12-07 23:19 UTC (first run of the current streak)
- Job / step: `analysis` → `Run ossf/scorecard-action@23f22cd43608bae7a1f1fa2603d7314dee9538a5`
- Likely cause: 2026/12/08 00:18:46 scorecard had an error: repo unreachable: GET https://api.github.com/repos/anefzaoui/misterdownloadmanager: 401 Bad credentials []

<details><summary>End of the job log</summary>

```
  Event name: push
  Fork repository: false
  Private repository: false
  Publication enabled: true
  Default branch: main
time="2026-12-07T23:49:15Z" level=info msg="Rate limit exceeded. Waiting 29m30.973695581s to retry..."
time="2026-12-08T00:18:46Z" level=info msg="Rate limit exceeded. Retrying..."
2026/12/08 00:18:46 scorecard had an error: repo unreachable: GET https://api.github.com/repos/anefzaoui/misterdownloadmanager: 401 Bad credentials []
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
