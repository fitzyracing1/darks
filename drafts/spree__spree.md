<!-- dark-draft: spree/spree -->
<!-- draft-state: ready -->
# Upstream issue draft: spree/spree

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/spree/spree/issues/new
- **Stars:** 15901 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Backend (MySQL)" workflow failing on main since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Backend (MySQL)** workflow (`.github/workflows/backend-mysql.yml`) on `main` has been failing since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/spree/spree/actions/runs/51491044127 — dark (conclusion: `failure`), 2026-12-24 02:23 UTC
- Dark since: 2026-12-24 02:23 UTC (first run of the current streak)
- Job / step: `Test core (MySQL, 3/3)` → `Run tests`
- Likely cause: Tests have failed for a parallel_test group. Use the following command to run the group again:

<details><summary>End of the job log</summary>

```
Failed examples:
rspec ./spec/models/spree/category_spec.rb:324 # Spree::Category when using another locale translates category fields
Randomized with seed 39467
4655 examples, 1 failure, 16 pendings
Tests have failed for a parallel_test group. Use the following command to run the group again:
TEST_ENV_NUMBER=2 PARALLEL_TEST_GROUPS=1 bin/rspec --format progress -r rspec_junit_formatter --format RspecJunitFormatter -o /home/runner/work/spree/spree/tmp/test-results/rspec/core-3-2.xml spec/finders/spree/line_ite…
Took 221 seconds (3:41)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining spree!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
