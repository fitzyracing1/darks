<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 233554 · **Generated:** 2026-12-16T18:33:46.139Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "check-test" workflow failing on dev since 2026-12-15
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **check-test** workflow (`.github/workflows/check-test.yml`) on `dev` has been failing since 2026-12-15. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49870152579 — dark (conclusion: `failure`), 2026-12-16 18:18 UTC
- Dark since: 2026-12-15 12:31 UTC (first run of the current streak)
- Job / step: `build web` → `Build Rune Web`
- Likely cause: | web-icons failed (1)

<details><summary>End of the job log</summary>

```
    at async asyncRunEntryPointWithESMLoader (node:internal/modules/run_main:117:5)
Node.js v22.23.4
Exception: /home/runner/_work/opencode/opencode/packages/desktop/scripts/web.ps1:446
Line |
 446 |    if ($LASTEXITCODE) { throw "web-icons failed ($LASTEXITCODE)" }
     |                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     | web-icons failed (1)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
