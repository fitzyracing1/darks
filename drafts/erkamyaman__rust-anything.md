<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 18485 · **Generated:** 2026-12-27T00:52:20.466Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Published documentation agent checks", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Published documentation agent checks (`.github/workflows/public-agent-checks.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/51901967983 — dark (conclusion: `failure`), 2026-12-26 05:18 UTC
- Dark since: 2026-12-21 05:19 UTC (first run of the current streak)
- Job / step: `verify` → `Run node website/scripts/agents/check.mjs https://rustanything.ai`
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

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/52023107193 — dark (conclusion: `cancelled`), 2026-12-26 23:11 UTC
- Dark since: 2026-12-26 23:11 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
