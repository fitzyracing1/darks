<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 22507 · **Generated:** 2026-12-09T00:54:53.033Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CodeQL", "Website")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/48191136439 — dark (conclusion: `failure`), 2026-12-08 23:54 UTC
- Dark since: 2026-12-08 15:58 UTC (first run of the current streak)
- Job / step: `rust` → `Run github/codeql-action/analyze@915412ff23e8b7659517e607487dbeae018f2934`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID C000:45793:41D3CF:B88293:6B189E55 and timestamp 2026-12-09 00:18:29 UTC. For more on scraping GitHub and how it may affect 

<details><summary>End of the job log</summary>

```
Analysis produced the following metric data:
|                            Metric                            | Value |
+--------------------------------------------------------------+-------+
| Total number of Rust files that were extracted without error |   389 |
| Total number of Rust files that were extracted with errors   |     4 |
Post-processing sarif files: ["/home/runner/work/misterdownloadmanager/results/rust.sarif"]
Adding fingerprints to SARIF file. See https://docs.github.com/en/code-security/reference/code-scanning/sarif-support-for-code-scanning#data-for-preventing-duplicated-alerts for more information.
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID C000:45793:41D3CF:B88293:6B189E55 and timestamp 2026-12-09 00:18:29 UTC. For more on scraping…
```

</details>

### Website (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/48191136185 — dark (conclusion: `failure`), 2026-12-08 23:54 UTC
- Dark since: 2026-12-08 17:47 UTC (first run of the current streak)
- Job / step: `build` → `Build the site`
- Likely cause: error: the latest release couldn't be read from GitHub (see above), so the site isn't built: with Cargo.toml's version (0.6.0-pre.1) its download links could point at files not published yet.

<details><summary>End of the job log</summary>

```
Successfully set up CPython (3.12.16)
Collecting markdown==3.11.4 (from -r tools/website/requirements.txt (line 5))
  Downloading markdown-3.11.4-py3-none-any.whl (119 kB)
Installing collected packages: markdown
Successfully installed markdown-3.11.4
github repos/anefzaoui/misterdownloadmanager/releases/latest: HTTP Error 403: Forbidden
error: the latest release couldn't be read from GitHub (see above), so the site isn't built: with Cargo.toml's version (0.6.0-pre.1) its download links could point at files not published yet.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
