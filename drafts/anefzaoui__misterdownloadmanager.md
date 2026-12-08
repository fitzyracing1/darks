<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 22419 · **Generated:** 2026-12-08T18:40:28.576Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Android (`.github/workflows/android.yml`): [issue #2736](https://github.com/anefzaoui/misterdownloadmanager/issues/2736) "Bugs: Android", [issue #2743](https://github.com/anefzaoui/misterdownloadmanager/issues/2743) "Ideas: Android"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CodeQL", "Scorecard", "Website")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/48100200676 — dark (conclusion: `failure`), 2026-12-08 15:58 UTC
- Dark since: 2026-12-08 15:58 UTC (first run of the current streak)
- Job / step: `rust` → `Run github/codeql-action/analyze@915412ff23e8b7659517e607487dbeae018f2934`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 1B04:CDB77:F2FD0:171F0F:6B182D22 and timestamp 2026-12-08 16:15:30 UTC. For more on scraping GitHub and how it may affect y

<details><summary>End of the job log</summary>

```
+--------------------------------------------------------------+-------+
| Total number of Rust files that were extracted with errors   |     4 |
| Total number of Rust files that were extracted without error |   387 |
Post-processing sarif files: ["/home/runner/work/misterdownloadmanager/results/rust.sarif"]
Adding fingerprints to SARIF file. See https://docs.github.com/en/code-security/reference/code-scanning/sarif-support-for-code-scanning#data-for-preventing-duplicated-alerts for more information.
Uploading results
##[warning]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 1B04:CDB77:F2FD0:171F0F:6B182D22 and timestamp 2026-12-08 16:15:30 UTC. For more on scrapin…
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 1B04:CDB77:F2FD0:171F0F:6B182D22 and timestamp 2026-12-08 16:15:30 UTC. For more on scraping …
```

</details>

### Scorecard (`.github/workflows/scorecard.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/48122472170 — dark (conclusion: `failure`), 2026-12-08 17:47 UTC
- Dark since: 2026-12-08 17:47 UTC (first run of the current streak)
- Job / step: `analysis` → `Run ossf/scorecard-action@23f22cd43608bae7a1f1fa2603d7314dee9538a5`
- Likely cause: 2026/12/08 18:23:47 scorecard had an error: repo unreachable: GET https://api.github.com/repos/anefzaoui/misterdownloadmanager: 401 Bad credentials []

<details><summary>End of the job log</summary>

```
"type": "User",
"url": "https://api.github.com/users/anefzaoui",
"user_view_type": "public"
}
}
time="2026-12-08T17:57:20Z" level=info msg="Rate limit exceeded. Waiting 26m26.393378525s to retry..."
time="2026-12-08T18:23:47Z" level=info msg="Rate limit exceeded. Retrying..."
2026/12/08 18:23:47 scorecard had an error: repo unreachable: GET https://api.github.com/repos/anefzaoui/misterdownloadmanager: 401 Bad credentials []
```

</details>

### Website (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/48122471808 — dark (conclusion: `failure`), 2026-12-08 17:47 UTC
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
