<!-- dark-draft: Fei-Craft/DS-Bot -->
<!-- draft-state: ready -->
# Upstream issue draft: Fei-Craft/DS-Bot

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Fei-Craft/DS-Bot/issues/new
- **Stars:** 9826 · **Generated:** 2026-12-05T06:43:45.518Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Nightly Release", "Test")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Nightly Release (`.github/workflows/nightly-release.yml`)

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

### Test (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/Fei-Craft/DS-Bot/actions/runs/47404641857 — dark (conclusion: `failure`), 2026-12-04 19:05 UTC
- Dark since: 2026-12-04 19:05 UTC (first run of the current streak)
- Job / step: `windows-latest · Node 24 (shard 1/4)` → `Run unit tests (Windows shard 1/4)`
- Likely cause: expected: true,

<details><summary>End of the job log</summary>

```
    generatedMessage: false,
    code: 'ERR_ASSERTION',
    actual: false,
    expected: true,
    operator: 'strictEqual',
    diff: 'simple'
  }
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining DS-Bot!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
