<!-- dark-draft: spree/spree -->
<!-- draft-state: ready -->
# Upstream issue draft: spree/spree

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/spree/spree/issues/new
- **Stars:** 15909 · **Generated:** 2026-12-27T12:38:10.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Backend (MySQL)", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Backend (MySQL) (`.github/workflows/backend-mysql.yml`)

- Latest run on `main`: https://github.com/spree/spree/actions/runs/52043993351 — dark (conclusion: `failure`), 2026-12-27 02:23 UTC
- Dark since: 2026-12-26 02:23 UTC (first run of the current streak)
- Job / step: `Test api (MySQL, 2/2)` → `Run tests`
- Likely cause: Tests have failed for a parallel_test group. Use the following command to run the group again:

<details><summary>End of the job log</summary>

```
1023 examples, 0 failures
Randomized with seed 33342
Tests Failed
3845 examples, 1 failure
Tests have failed for a parallel_test group. Use the following command to run the group again:
TEST_ENV_NUMBER=3 PARALLEL_TEST_GROUPS=1 bundle exec rspec --format progress -r rspec_junit_formatter --format RspecJunitFormatter -o /home/runner/work/spree/spree/tmp/test-results/rspec/api-2-3.xml spec/controllers/con…
Took 147 seconds (2:27)
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/spree/spree/actions/runs/52082784575 — dark (conclusion: `failure`), 2026-12-27 08:40 UTC
- Dark since: 2026-12-27 08:35 UTC (first run of the current streak)
- Job / step: `Backend / Test core (PostgreSQL, 3/3)` → `Run tests`
- Likely cause: Tests have failed for a parallel_test group. Use the following command to run the group again:

<details><summary>End of the job log</summary>

```
Line Coverage: 62.4% (28301 / 45352)
Tests Failed
4470 examples, 14 failures, 2 pendings
Tests have failed for a parallel_test group. Use the following command to run the group again:
TEST_ENV_NUMBER=3 PARALLEL_TEST_GROUPS=1 bin/rspec --format progress -r rspec_junit_formatter --format RspecJunitFormatter -o /home/runner/work/spree/spree/tmp/test-results/rspec/core-3-3.xml spec/jobs/spree/collections…
TEST_ENV_NUMBER=4 PARALLEL_TEST_GROUPS=1 bin/rspec --format progress -r rspec_junit_formatter --format RspecJunitFormatter -o /home/runner/work/spree/spree/tmp/test-results/rspec/core-3-4.xml spec/db/sample_data/collect…
Took 173 seconds (2:53)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining spree!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
