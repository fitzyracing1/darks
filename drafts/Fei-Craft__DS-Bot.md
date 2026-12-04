<!-- dark-draft: Fei-Craft/DS-Bot -->
<!-- draft-state: ready -->
# Upstream issue draft: Fei-Craft/DS-Bot

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Fei-Craft/DS-Bot/issues/new
- **Stars:** 9754 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Package & Native", "Test", "Nightly Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Package & Native (`.github/workflows/package.yml`)

- Latest run on `main`: https://github.com/Fei-Craft/DS-Bot/actions/runs/47181111877 — dark (conclusion: `failure`), 2026-12-03 19:05 UTC
- Dark since: 2026-12-03 19:05 UTC (first run of the current streak)
- Job / step: `Desktop app package (macOS x64)` → `Install from the zip and check`
- Likely cause: check-packed: FAILED: src/material.css no longer matches the page: body:not([data-bt-material="off"]):not([data-bt-bg]) .dsb-main[data-classic] .dsb-classic-bar:not([data-blank]); mock model log: <missing>

<details><summary>End of the job log</summary>

```
DS Bot: start window: handoffShow at ready + 1069 ms
DS Bot: start window: cross-fade at ready + 1072 ms
DS Bot: start window: handoffDone at handoffShow + 428 ms
DS Bot: start window: team window shown (focused) at ready + 1870 ms
check-packed: FAILED: src/material.css no longer matches the page: body:not([data-bt-material="off"]):not([data-bt-bg]) .dsb-main[data-classic] .dsb-classic-bar:not([data-blank]); mock model log: <missing>
Debugger ending on ws://127.0.0.1:49241/6fece333-33af-4bd8-b2a6-811b2a67ccb7
For help, see: https://nodejs.org/learn/getting-started/debugging
##[error]Process completed with exit code 1.
```

</details>

### Test (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/Fei-Craft/DS-Bot/actions/runs/47181526704 — dark (conclusion: `failure`), 2026-12-03 19:07 UTC
- Dark since: 2026-12-03 19:07 UTC (first run of the current streak)
- Job / step: `windows-latest · Node 24 (shard 3/4)` → `Run unit tests (Windows shard 3/4)`
- Likely cause: expected: 2,

<details><summary>End of the job log</summary>

```
    generatedMessage: true,
    code: 'ERR_ASSERTION',
    actual: 0,
    expected: 2,
    operator: 'strictEqual',
    diff: 'simple'
  }
##[error]Process completed with exit code 1.
```

</details>

### Nightly Release (`.github/workflows/nightly-release.yml`)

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
