<!-- dark-draft: EL4CTEO/fast-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: EL4CTEO/fast-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/EL4CTEO/fast-anything/issues/new
- **Stars:** 8736 · **Generated:** 2026-12-31T12:37:59.785Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "ci" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **ci** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/EL4CTEO/fast-anything/actions/runs/52839504936 — dark (conclusion: `failure`), 2026-12-30 21:03 UTC
- Dark since: 2026-12-30 21:03 UTC (first run of the current streak)
- Job / step: `verify (windows-latest)` → `Run npm test`
- Likely cause: expected: true,

<details><summary>End of the job log</summary>

```
    generatedMessage: false,
    code: 'ERR_ASSERTION',
    actual: 0,
    expected: true,
    operator: '==',
    diff: 'simple'
  }
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fast-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
