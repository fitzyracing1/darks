<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 22003 · **Generated:** 2026-12-07T06:57:43.839Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Android (`.github/workflows/android.yml`): [issue #2736](https://github.com/anefzaoui/misterdownloadmanager/issues/2736) "Bugs: Android", [issue #2743](https://github.com/anefzaoui/misterdownloadmanager/issues/2743) "Ideas: Android"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "CodeQL", "Website")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47754089335 — dark (conclusion: `cancelled`), 2026-12-07 05:08 UTC
- Dark since: 2026-12-06 16:36 UTC (first run of the current streak)
- Likely cause: run cancelled

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47754089207 — dark (conclusion: `cancelled`), 2026-12-07 05:08 UTC
- Dark since: 2026-12-06 22:22 UTC (first run of the current streak)
- Likely cause: run cancelled

### Website (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/47754136709 — dark (conclusion: `failure`), 2026-12-07 05:09 UTC
- Dark since: 2026-12-07 04:57 UTC (first run of the current streak)
- Job / step: `build` → `Build the site`
- Likely cause: error: the latest release couldn't be read from GitHub (see above), so the site isn't built: with Cargo.toml's version (0.6.0-pre.1) its download links could point at files not published yet.

<details><summary>End of the job log</summary>

```
Successfully set up CPython (3.12.16)
Collecting markdown==3.11.3 (from -r tools/website/requirements.txt (line 5))
  Downloading markdown-3.11.3-py3-none-any.whl (116 kB)
Installing collected packages: markdown
Successfully installed markdown-3.11.3
github repos/anefzaoui/misterdownloadmanager/releases/latest: HTTP Error 403: Forbidden
error: the latest release couldn't be read from GitHub (see above), so the site isn't built: with Cargo.toml's version (0.6.0-pre.1) its download links could point at files not published yet.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
