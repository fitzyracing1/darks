<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 17815 · **Generated:** 2026-12-21T12:40:06.397Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Published documentation agent checks")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/50748896759 — dark (conclusion: `failure`), 2026-12-21 07:10 UTC
- Dark since: 2026-12-18 15:28 UTC (first run of the current streak)
- Job / step: `macos` → `Gate every demo port`
- Likely cause: rests on  16 error messages not compared

<details><summary>End of the job log</summary>

```
pass  canary       8 recorded calls of 1 function replayed with a changed expected answer, and every one was reported as different
pass  held-out     44 fresh and 50 perturbed inputs match the original (seed 381710403, 0.7s); boundary: 0 inputs around 0 constants; 15 constants unused; asked again, the original gives the recorded answer to all 265 r…
Gate failed.
Not ready. No difference was found, but a check failed.
  tested    265 recorded calls, the replay with 8 changed answers, 94 new inputs
  rests on  16 error messages not compared
Inspect saved evidence with rust-anything next /Users/runner/work/rust-anything/rust-anything/demo/fixtures/ts-ignore-rs
##[error]Process completed with exit code 1.
```

</details>

### Published documentation agent checks (`.github/workflows/public-agent-checks.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/50734393417 — dark (conclusion: `failure`), 2026-12-21 05:19 UTC
- Dark since: 2026-12-21 05:19 UTC (first run of the current streak)
- Job / step: `verify` → `Run node website/scripts/agents/check-a2a.mjs https://rustanything.ai`
- Likely cause: expected: 200,

<details><summary>End of the job log</summary>

```
  code: 'ERR_ASSERTION',
  actual: 429,
  expected: 200,
  operator: 'strictEqual',
  diff: 'simple'
}
Node.js v24.24.0
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
