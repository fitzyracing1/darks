<!-- dark-draft: future-agi/omega -->
<!-- draft-state: ready -->
# Upstream issue draft: future-agi/omega

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/future-agi/omega/issues/new
- **Stars:** 8517 · **Generated:** 2027-01-01T12:38:51.375Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Omega OSS CI", "Journeys", "Security scanning")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Omega OSS CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/53129242668 — dark (conclusion: `failure`), 2027-01-01 11:02 UTC
- Dark since: 2026-12-25 17:39 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Journeys (`.github/workflows/journeys.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/53129242597 — dark (conclusion: `failure`), 2027-01-01 11:02 UTC
- Dark since: 2026-12-29 04:20 UTC (first run of the current streak)
- Job / step: `walk (core)` → `Run the walk`
- Likely cause: walk: FAILED: full-screen chat, trust accepted

<details><summary>End of the job log</summary>

```
   ok: the reply shows the tool call
   ok: the tool's result: one line read
   ok: the final answer
   ok: the session is saved
== 4. The full-screen chat under a pty: the trust card, accepted
pty walk (accept): the screen did not show "and before most"; transcript in /home/runner/work/_temp/journey-core/core-walk.9TNYtQ/chat-tui-accept.txt
walk: FAILED: full-screen chat, trust accepted
##[error]Process completed with exit code 1.
```

</details>

### Security scanning (`.github/workflows/security.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/53111893427 — dark (conclusion: `failure`), 2027-01-01 08:16 UTC
- Dark since: 2027-01-01 08:16 UTC (first run of the current streak)
- Job / step: `CodeQL (public repository only)` → `Upload the analysis`
- Likely cause: Unknown error: {"msg":"Gzipped SARIF file is too large"}

<details><summary>End of the job log</summary>

```
Column kind mismatch between SARIF files. Using first seen value.
13 parts, 134 queries, 759 results
Job run UUID is 68e10ec8-d620-4b65-bcc2-ac0f3fb112d0.
Post-processing sarif files: ["/home/runner/work/_temp/codeql-merged/results.sarif"]
Adding fingerprints to SARIF file. See https://docs.github.com/en/code-security/reference/code-scanning/sarif-support-for-code-scanning#data-for-preventing-duplicated-alerts for more information.
Uploading results
##[warning]Unknown error: {"msg":"Gzipped SARIF file is too large"}
##[error]Unknown error: {"msg":"Gzipped SARIF file is too large"}
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining omega!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
