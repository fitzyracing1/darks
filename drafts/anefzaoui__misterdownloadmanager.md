<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 20676 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CodeQL", "Scorecard")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/46628751070 — dark (conclusion: `failure`), 2026-12-01 10:39 UTC
- Dark since: 2026-12-01 10:39 UTC (first run of the current streak)
- Job / step: `javascript-typescript` → `Run github/codeql-action/analyze@33d7b85da1a04171e211befe2c739303b9a4c066`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 9480:379436:C6258B:26A18EA:6B0EA46D and timestamp 2026-12-01 10:41:49 UTC. For more on scraping GitHub and how it may affec

<details><summary>End of the job log</summary>

```
Processed diagnostic messages (removed 0 due to limits, created 0 summary diagnostics for status page).
Interpreted diagnostic messages (26ms).
Exporting results to SARIF...
Exported results to SARIF (170ms).
CodeQL scanned 35 out of 35 HTML files, 30 out of 30 JavaScript files and 18 out of 18 GitHub Actions files in this invocation. Check the status page for overall coverage information: https://github.com/anefzaoui/mister…
Post-processing sarif files: ["/home/runner/work/misterdownloadmanager/results/javascript.sarif"]
Adding fingerprints to SARIF file. See https://docs.github.com/en/code-security/reference/code-scanning/sarif-support-for-code-scanning#data-for-preventing-duplicated-alerts for more information.
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 9480:379436:C6258B:26A18EA:6B0EA46D and timestamp 2026-12-01 10:41:49 UTC. For more on scrapi…
```

</details>

### Scorecard (`.github/workflows/scorecard.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/46628751117 — dark (conclusion: `failure`), 2026-12-01 10:39 UTC
- Dark since: 2026-12-01 10:39 UTC (first run of the current streak)
- Job / step: `analysis` → `Run ossf/scorecard-action@fa7117db83c52d787ae5a89f350999701505d78e`
- Likely cause: 2026/12/01 10:50:10 scorecard had an error: repo unreachable: GET https://api.github.com/repos/anefzaoui/misterdownloadmanager: 401 Bad credentials []

<details><summary>End of the job log</summary>

```
"type": "User",
"url": "https://api.github.com/users/anefzaoui",
"user_view_type": "public"
}
}
time="2026-12-01T10:39:46Z" level=info msg="Rate limit exceeded. Waiting 10m23.262391176s to retry..."
time="2026-12-01T10:50:10Z" level=info msg="Rate limit exceeded. Retrying..."
2026/12/01 10:50:10 scorecard had an error: repo unreachable: GET https://api.github.com/repos/anefzaoui/misterdownloadmanager: 401 Bad credentials []
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
