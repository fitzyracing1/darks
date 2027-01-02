<!-- dark-draft: HKUDS/Game-Anything -->
<!-- draft-state: ready -->
# Upstream issue draft: HKUDS/Game-Anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/HKUDS/Game-Anything/issues/new
- **Stars:** 10368 · **Generated:** 2027-01-02T18:33:31.683Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test" workflow failing on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/HKUDS/Game-Anything/actions/runs/53252801473 — dark (conclusion: `failure`), 2027-01-02 05:14 UTC
- Dark since: 2027-01-01 18:49 UTC (first run of the current streak)
- Job / step: `test (2)` → `Run npm test -- "--shard=$((GA_TEST_SHARD_INDEX + 1))/$GA_TEST_SHARD_COUNT"`
- Likely cause: expected: 864,

<details><summary>End of the job log</summary>

```
    generatedMessage: true,
    code: 'ERR_ASSERTION',
    actual: 874,
    expected: 864,
    operator: 'strictEqual',
    diff: 'simple'
  }
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Game-Anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
