<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 17976 · **Generated:** 2026-12-22T12:39:26.553Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Published documentation agent checks", "website")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/51013053923 — dark (conclusion: `cancelled`), 2026-12-22 08:40 UTC
- Dark since: 2026-12-18 15:28 UTC (first run of the current streak)
- Likely cause: run cancelled

### Published documentation agent checks (`.github/workflows/public-agent-checks.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/50979735190 — dark (conclusion: `failure`), 2026-12-22 05:18 UTC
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

### website (`.github/workflows/website.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/51029657820 — dark (conclusion: `failure`), 2026-12-22 10:05 UTC
- Dark since: 2026-12-22 10:05 UTC (first run of the current streak)
- Job / step: `build` → `Run npm test`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
      641 |     }
      642 |     expect(await page.evaluate(() => document.documentElement.scrollWidth)).toBe(320)
        at /home/runner/work/rust-anything/rust-anything/website/tests/website.spec.ts:639:107
    Error Context: .void/test-results/website-mobile-prompt-acti-2ad5b-e-agent-and-confirm-copying/error-context.md
  1 failed
    tests/website.spec.ts:629:1 › mobile prompt actions show the agent and confirm copying ─────────
  61 passed (52.7s)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
