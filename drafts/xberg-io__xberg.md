<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9744 · **Generated:** 2026-12-27T12:38:10.107Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 8 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +5 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52106448997 — dark (conclusion: `cancelled`), 2026-12-27 12:10 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52106449013 — dark (conclusion: `cancelled`), 2026-12-27 12:10 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52106449033 — dark (conclusion: `cancelled`), 2026-12-27 12:10 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52106448995 — dark (conclusion: `cancelled`), 2026-12-27 12:10 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52108612682 — dark (conclusion: `cancelled`), 2026-12-27 12:29 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52106448985 — dark (conclusion: `cancelled`), 2026-12-27 12:10 UTC
- Dark since: 2026-12-26 15:13 UTC (first run of the current streak)
- Job / step: `Android cargo check (arm64-v8a)`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52105592911 — dark (conclusion: `cancelled`), 2026-12-27 12:03 UTC
- Dark since: 2026-12-26 18:26 UTC (first run of the current streak)
- Job / step: `Bats on ubuntu-latest` → `Run the shell contract tests`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
ok 207 VLM auto gate should reject a successful listing containing zero tests
ok 208 VLM auto gate should reject duplicate collected regressions
ok 209 VLM auto gate should reject a collected regression that was not executed
ok 210 MIME verification should collect and execute both feature graphs with all 34 regressions
ok 211 MIME verification should reject an empty collected group before running it
ok 212 MIME verification should reject a collected group that executes zero regressions
ok 213 OCR orientation qualification should name every ignored two-table test
##[error]The operation was canceled.
```

</details>

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52101331032 — dark (conclusion: `cancelled`), 2026-12-27 11:25 UTC
- Dark since: 2026-12-27 10:42 UTC (first run of the current streak)
- Job / step: `docs / Build`
- Likely cause: The run was canceled by @Goldziher.

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
