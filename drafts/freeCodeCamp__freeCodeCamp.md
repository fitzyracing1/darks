<!-- dark-draft: freeCodeCamp/freeCodeCamp -->
<!-- draft-state: ready -->
# Upstream issue draft: freeCodeCamp/freeCodeCamp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/freeCodeCamp/freeCodeCamp/issues/new
- **Stars:** 459930 · **Generated:** 2026-12-05T06:43:45.518Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "i18n - Build Validation" workflow failing on main since 2026-12-04
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **i18n - Build Validation** workflow (`.github/workflows/i18n-validate-builds.yml`) on `main` has been failing since 2026-12-04. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/freeCodeCamp/freeCodeCamp/actions/runs/47427366744 — dark (conclusion: `failure`), 2026-12-04 21:18 UTC
- Dark since: 2026-12-04 18:55 UTC (first run of the current streak)
- Job / step: `Validate i18n Builds` → `Validate Challenge Files`
- Likely cause: [ELIFECYCLE] Command failed with exit code 1.

<details><summary>End of the job log</summary>

```
=== arabic ===
/learn/python-v9/workshop-salary-tracker/step-13 appears more than once: 6b102f9dd23e5912253b0c8a and 68c80c1a8e58febb77120bbc
/learn/python-v9/workshop-salary-tracker/step-40 appears more than once: 68cab17ac51b861a8458c42d and 6b0fe1c25c3d16d9ab05a0a9
/learn/introduction-to-oop-in-python/workshop-salary-tracker/step-13 appears more than once: 6b102f9dd23e5912253b0c8a and 68c80c1a8e58febb77120bbc
/learn/introduction-to-oop-in-python/workshop-salary-tracker/step-40 appears more than once: 68cab17ac51b861a8458c42d and 6b0fe1c25c3d16d9ab05a0a9
[ELIFECYCLE] Command failed with exit code 1.
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining freeCodeCamp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
