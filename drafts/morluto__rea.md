<!-- dark-draft: morluto/rea -->
<!-- draft-state: ready -->
# Upstream issue draft: morluto/rea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/morluto/rea/issues/new
- **Stars:** 500886 · **Generated:** 2026-12-16T06:40:59.346Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CodeQL production", "Release", "Triage labels")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CodeQL production (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/49732314664 — dark (conclusion: `cancelled`), 2026-12-16 06:09 UTC
- Dark since: 2026-12-15 17:55 UTC (first run of the current streak)
- Likely cause: run cancelled

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/49733289272 — dark (conclusion: `cancelled`), 2026-12-16 06:15 UTC
- Dark since: 2026-12-15 18:26 UTC (first run of the current streak)
- Likely cause: run cancelled

### Triage labels (`.github/workflows/labeler.yml`)

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/49725943762 — dark (conclusion: `failure`), 2026-12-16 05:22 UTC
- Dark since: 2026-12-15 22:27 UTC (first run of the current streak)
- Job / step: `route` → `Apply routing labels`
- Likely cause: .github/actions/triage-labels/route.rb:47:in 'api': GitHub API request failed (exit 1) (RuntimeError)

<details><summary>End of the job log</summary>

```
gh: Resource not accessible by integration (HTTP 403)
.github/actions/triage-labels/route.rb:47:in `api': GitHub API request failed (exit 1) (RuntimeError)
	from .github/actions/triage-labels/route.rb:124:in `call'
	from .github/actions/triage-labels/route.rb:124:in `apply'
	from .github/actions/triage-labels/route.rb:146:in `block in <main>'
	from .github/actions/triage-labels/route.rb:145:in `each'
	from .github/actions/triage-labels/route.rb:145:in `<main>'
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
