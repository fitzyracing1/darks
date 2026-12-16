<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 233408 · **Generated:** 2026-12-16T06:40:59.346Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "check-test" workflow failing on dev since 2026-12-15
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **check-test** workflow (`.github/workflows/check-test.yml`) on `dev` has been failing since 2026-12-15. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49730827321 — dark (conclusion: `failure`), 2026-12-16 05:58 UTC
- Dark since: 2026-12-15 12:31 UTC (first run of the current streak)
- Job / step: `build web` → `Build Rune Web`
- Likely cause: 611 |        throw ("Web bundle size budget exceeded: " + ($budgetFailures - …

<details><summary>End of the job log</summary>

```
Exception: /home/runner/_work/opencode/opencode/packages/desktop/scripts/web.ps1:611
Line |
 611 |        throw ("Web bundle size budget exceeded: " + ($budgetFailures - …
     |        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     | Web bundle size budget exceeded: app_bg.wasm raw size 33.83 MiB
     | (35,468,767 B) exceeded WASM_BUDGET_RAW_MB=33.50 MiB; app_bg.wasm.br
     | size 10.10 MiB (10,595,154 B) exceeded WASM_BUDGET_BR_MB=10.00 MiB
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
