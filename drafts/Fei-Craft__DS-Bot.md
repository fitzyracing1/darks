<!-- dark-draft: Fei-Craft/DS-Bot -->
<!-- draft-state: ready -->
# Upstream issue draft: Fei-Craft/DS-Bot

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Fei-Craft/DS-Bot/issues/new
- **Stars:** 9841 · **Generated:** 2026-12-05T12:38:43.768Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Test (`.github/workflows/test.yml`): [issue #3230](https://github.com/Fei-Craft/DS-Bot/issues/3230) "ci: wire cloud-auth tests into test.yml and fix pre-existing Windows dev CI failures"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Nightly Release" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Nightly Release** workflow (`.github/workflows/nightly-release.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Fei-Craft/DS-Bot/actions/runs/47414354432 — dark (conclusion: `failure`), 2026-12-04 20:01 UTC
- Dark since: 2026-12-03 20:02 UTC (first run of the current streak)
- Job / step: `Verify ds-bot (dev)` → `Run npm test`
- Likely cause: expected: true,

<details><summary>End of the job log</summary>

```
    generatedMessage: false,
    code: 'ERR_ASSERTION',
    actual: false,
    expected: true,
    operator: '==',
    diff: 'simple'
  }
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining DS-Bot!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
