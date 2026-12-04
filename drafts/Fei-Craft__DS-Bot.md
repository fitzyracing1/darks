<!-- dark-draft: Fei-Craft/DS-Bot -->
<!-- draft-state: ready -->
# Upstream issue draft: Fei-Craft/DS-Bot

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Fei-Craft/DS-Bot/issues/new
- **Stars:** 9810 · **Generated:** 2026-12-04T18:40:59.978Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Nightly Release" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Nightly Release** workflow (`.github/workflows/nightly-release.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Fei-Craft/DS-Bot/actions/runs/47191662116 — dark (conclusion: `failure`), 2026-12-03 20:02 UTC
- Dark since: 2026-12-03 20:02 UTC (first run of the current streak)
- Job / step: `Nightly package (Linux x64)` → `Check packaged Linux app`
- Likely cause: [3049:1203/201237.193068:ERROR:ui/gfx/x/connection.cc:66] X connection error received.

<details><summary>End of the job log</summary>

```
DS Bot: start window: handoffShow at ready + 804 ms
DS Bot: start window: cross-fade at ready + 804 ms
DS Bot: start window: team window shown (focused) at ready + 1036 ms
check-packed: FAILED: src/material.css no longer matches the page: body:not([data-bt-material="off"]):not([data-bt-bg]) .dsb-main[data-classic] .dsb-classic-bar:not([data-blank]); mock model log: <missing>
Waiting for the debugger to disconnect...
[3049:1203/201237.192206:ERROR:ui/gfx/x/connection.cc:66] X connection error received.
[3049:1203/201237.193068:ERROR:ui/gfx/x/connection.cc:66] X connection error received.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining DS-Bot!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
