<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 21797 · **Generated:** 2026-12-06T12:40:03.728Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CodeQL", "Website")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47642962060 — dark (conclusion: `failure`), 2026-12-06 11:16 UTC
- Dark since: 2026-12-06 11:16 UTC (first run of the current streak)
- Job / step: `rust` → `Run github/codeql-action/analyze@1bd86f2fdb4b86187fa4059f16f31a3202acc9ea`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 9840:12C181:223841:616A47:6B155257 and timestamp 2026-12-06 12:17:27 UTC. For more on scraping GitHub and how it may affect

<details><summary>End of the job log</summary>

```
+--------------------------------------------------------------+-------+
| Total number of Rust files that were extracted without error |   373 |
| Total number of Rust files that were extracted with errors   |     3 |
Post-processing sarif files: ["/home/runner/work/misterdownloadmanager/results/rust.sarif"]
Adding fingerprints to SARIF file. See https://docs.github.com/en/code-security/reference/code-scanning/sarif-support-for-code-scanning#data-for-preventing-duplicated-alerts for more information.
Uploading results
##[warning]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 9840:12C181:223841:616A47:6B155257 and timestamp 2026-12-06 12:17:27 UTC. For more on scrap…
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 9840:12C181:223841:616A47:6B155257 and timestamp 2026-12-06 12:17:27 UTC. For more on scrapin…
```

</details>

### Website (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47642962017 — dark (conclusion: `failure`), 2026-12-06 11:16 UTC
- Dark since: 2026-12-06 11:16 UTC (first run of the current streak)
- Job / step: `deploy` → `Run actions/deploy-pages@d6db90164ac5ed86f2b6aed7e0febac5b3c0c03e`
- Likely cause: Error: Failed to create deployment (status: 403) with build version 21f061591fb2d42431dbaeec8d4acfa4306a85f6. Request ID 33A9:1BFAAA:AFB422:11D294E:6B154E5E Ensure GITHUB_TOKEN has permission "pages: write".

<details><summary>End of the job log</summary>

```
Found 1 artifact(s)
Creating Pages deployment with payload:
{
	"artifact_id": 15985422502,
	"pages_build_version": "21f061591fb2d42431dbaeec8d4acfa4306a85f6",
	"oidc_token": "***"
}
##[error]Creating Pages deployment failed
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
