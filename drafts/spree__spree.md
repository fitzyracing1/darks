<!-- dark-draft: spree/spree -->
<!-- draft-state: ready -->
# Upstream issue draft: spree/spree

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/spree/spree/issues/new
- **Stars:** 15905 · **Generated:** 2026-12-26T12:37:02.128Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Backend (MySQL)" workflow failing on main since 2026-12-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Backend (MySQL)** workflow (`.github/workflows/backend-mysql.yml`) on `main` has been failing since 2026-12-26. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/spree/spree/actions/runs/51883479745 — dark (conclusion: `failure`), 2026-12-26 02:23 UTC
- Dark since: 2026-12-26 02:23 UTC (first run of the current streak)
- Job / step: `Test api (MySQL, 2/2)` → `Run tests`
- Likely cause: Tests have failed for a parallel_test group. Use the following command to run the group again:

<details><summary>End of the job log</summary>

```
Finished in 1 minute 51.32 seconds (files took 7.03 seconds to load)
1023 examples, 0 failures
Randomized with seed 1616
3845 examples, 1 failure
Tests have failed for a parallel_test group. Use the following command to run the group again:
TEST_ENV_NUMBER=3 PARALLEL_TEST_GROUPS=1 bundle exec rspec --format progress -r rspec_junit_formatter --format RspecJunitFormatter -o /home/runner/work/spree/spree/tmp/test-results/rspec/api-2-3.xml spec/controllers/con…
Took 118 seconds (1:58)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining spree!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
