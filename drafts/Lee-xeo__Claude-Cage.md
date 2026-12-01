<!-- dark-draft: Lee-xeo/Claude-Cage -->
<!-- draft-state: ready -->
# Upstream issue draft: Lee-xeo/Claude-Cage

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Lee-xeo/Claude-Cage/issues/new
- **Stars:** 9818 · **Generated:** 2026-12-01T12:54:35.103Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Three-platform checks and test packages", "Website and public releases")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Three-platform checks and test packages (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/Lee-xeo/Claude-Cage/actions/runs/46635585753 — dark (conclusion: `cancelled`), 2026-12-01 11:21 UTC
- Dark since: 2026-11-30 12:08 UTC (first run of the current streak)
- Likely cause: run cancelled

### Website and public releases (`.github/workflows/www.yml`)

- Latest run on `main`: https://github.com/Lee-xeo/Claude-Cage/actions/runs/46637285815 — dark (conclusion: `failure`), 2026-12-01 11:31 UTC
- Dark since: 2026-12-01 11:31 UTC (first run of the current streak)
- Job / step: `build` → `Run ./.github/actions/build-website`
- Likely cause: Public download failed: HTTP 403 (/repos/Lee-xeo/Claude-Cage/releases)

<details><summary>End of the job log</summary>

```
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 145.249062
##[end-action id=__self.__run_4;outcome=success;conclusion=success;duration_ms=182]
##[start-action display=Resolve the public download version;id=__self.__run_5]
Public download failed: HTTP 403 (/repos/Lee-xeo/Claude-Cage/releases)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Claude-Cage!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
