<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 10032 · **Generated:** 2026-12-11T06:53:18.257Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("Deploy Docs to GitHub Pages", "Publish Images", "Grading integrity", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Deploy Docs to GitHub Pages (`.github/workflows/deploy-docs.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/48720615003 — dark (conclusion: `failure`), 2026-12-11 05:25 UTC
- Dark since: 2026-12-10 01:35 UTC (first run of the current streak)
- Job / step: `Build Docusaurus` → `Build docs`
- Likely cause: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL  @aisoc/docs@0.0.1 build: 'docusaurus build'

<details><summary>End of the job log</summary>

```
  "reason": "Expected a closing tag for `<region>` (162:229-162:237) before the end of `tableData`",
  "ruleId": "end-tag-mismatch",
  "source": "mdast-util-mdx-jsx"
}
/home/runner/work/AiSOC/AiSOC/apps/docs:
 ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL  @aisoc/docs@0.0.1 build: `docusaurus build`
Exit status 1
##[error]Process completed with exit code 1.
```

</details>

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/48720614982 — dark (conclusion: `failure`), 2026-12-11 05:25 UTC
- Dark since: 2026-12-11 05:25 UTC (first run of the current streak)
- Job / step: `connectors (amd64)` → `Run docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 0497:133637:10B168:1B274F:6B1B93FB and timestamp 2026-12-11 06:11:07 UTC. For more on scraping GitHub and how it may affect

<details><summary>End of the job log</summary>

```
  "name": "builder-e7102833-e235-49a5-a163-470eec1d03d5",
  "driver": "docker-container",
  "lastActivity": "2026-12-11T06:11:01.000Z"
}
builder-e7102833-e235-49a5-a163-470eec1d03d50: v0.35.2
Logging into ghcr.io...
Login Succeeded!
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 0497:133637:10B168:1B274F:6B1B93FB and timestamp 2026-12-11 06:11:07 UTC. For more on scrapin…
```

</details>

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/48720588792 — dark (conclusion: `failure`), 2026-12-11 05:25 UTC
- Dark since: 2026-12-11 05:25 UTC (first run of the current streak)
- Job / step: `No run on main ended cancelled` → `Ask the Actions API what actually ran`
- Likely cause: FAIL: could not read the Actions API for beenuar/AiSOC: HTTP Error 403: Forbidden

<details><summary>End of the job log</summary>

```
branch 'main' set up to track 'origin/main'.
e35658c53c082671b85137ab0f993c367e67af04
Successfully set up CPython (3.11.18)
[notice] A new release of pip is available: 26.3 -> 26.3.1
[notice] To update, run: pip install --upgrade pip
self-test OK — classifier separates cancelled from successful, honours the 2 recorded exception(s), ignores runs before the window, neither an empty fetch nor an undateable one is a pass, and the reported window is deri…
FAIL: could not read the Actions API for beenuar/AiSOC: HTTP Error 403: Forbidden
##[error]Process completed with exit code 2.
```

</details>

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/48720615252 — dark (conclusion: `failure`), 2026-12-11 05:25 UTC
- Dark since: 2026-12-11 05:25 UTC (first run of the current streak)
- Job / step: `Analyze (go)` → `Perform CodeQL Analysis`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 8420:60975:10F8DB8:2FDD38C:6B1B91FD and timestamp 2026-12-11 06:02:37 UTC. For more on scraping GitHub and how it may affec

<details><summary>End of the job log</summary>

```
Processed diagnostic messages (removed 0 due to limits, created 0 summary diagnostics for status page).
Interpreted diagnostic messages (33ms).
Exporting results to SARIF...
Exported results to SARIF (232ms).
CodeQL scanned 107 out of 178 Go files and 1 out of 1 HTML files in this invocation. Check the status page for overall coverage information: https://github.com/beenuar/AiSOC/security/code-scanning/tools/CodeQL/status/
Post-processing sarif files: ["/home/runner/work/AiSOC/results/go.sarif"]
Adding fingerprints to SARIF file. See https://docs.github.com/en/code-security/reference/code-scanning/sarif-support-for-code-scanning#data-for-preventing-duplicated-alerts for more information.
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 8420:60975:10F8DB8:2FDD38C:6B1B91FD and timestamp 2026-12-11 06:02:37 UTC. For more on scrapi…
```

</details>

### OpenSSF Scorecard (`.github/workflows/scorecard.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/48720615208 — dark (conclusion: `cancelled`), 2026-12-11 05:25 UTC
- Dark since: 2026-12-11 05:25 UTC (first run of the current streak)
- Job / step: `Scorecard analysis` → `Run analysis`
- Likely cause: The job has exceeded the maximum execution time of 15m0s

<details><summary>End of the job log</summary>

```
"subscriptions_url": "https://api.github.com/users/beenuar/subscriptions",
"type": "User",
"url": "https://api.github.com/users/beenuar",
"user_view_type": "public"
}
}
time="2026-12-11T05:59:42Z" level=info msg="Rate limit exceeded. Waiting 28m53.930528261s to retry..."
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
