<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 18181 · **Generated:** 2026-12-24T00:50:04.555Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Published documentation agent checks" workflow failing on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Published documentation agent checks** workflow (`.github/workflows/public-agent-checks.yml`) on `main` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/51254905941 — dark (conclusion: `failure`), 2026-12-23 05:18 UTC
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
