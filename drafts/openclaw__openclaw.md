<!-- dark-draft: openclaw/openclaw -->
<!-- draft-state: ready -->
# Upstream issue draft: openclaw/openclaw

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/openclaw/openclaw/issues/new
- **Stars:** 396546 · **Generated:** 2026-12-21T06:50:21.259Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Docs")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/50744746605 — dark (conclusion: `failure`), 2026-12-21 06:40 UTC
- Dark since: 2026-12-21 06:29 UTC (first run of the current streak)
- Job / step: `security-fast` → `Check main push shutdown and suppression regressions`
- Likely cause: bun-shutdown failed (exit 2)

<details><summary>End of the job log</summary>

```
     14| import { isSqliteLockError } from "../infra/sqlite-error-diagnostics.j…
 ❯ src/plugins/plugin-source-capture-directory.ts:28:1
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
 Test Files  1 failed (1)
      Tests  no tests
   Start at  06:43:51
   Duration  15.56s (worker 97%, environment 3%)
##[error]Error: Error: Compiled subprocess build failed with exit code 1
```

</details>

### Docs (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/50744961456 — dark (conclusion: `skipped`), 2026-12-21 06:41 UTC
- Dark since: 2026-12-21 06:41 UTC (first run of the current streak)
- Likely cause: run skipped

If this is already known or expected, feel free to close. Thanks for maintaining openclaw!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
