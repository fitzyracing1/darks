<!-- dark-draft: spree/spree -->
<!-- draft-state: ready -->
# Upstream issue draft: spree/spree

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/spree/spree/issues/new
- **Stars:** 15903 · **Generated:** 2026-12-24T18:36:16.920Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Backend (MySQL)", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Backend (MySQL) (`.github/workflows/backend-mysql.yml`)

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

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/spree/spree/actions/runs/51607191863 — dark (conclusion: `failure`), 2026-12-24 14:42 UTC
- Dark since: 2026-12-24 14:19 UTC (first run of the current streak)
- Job / step: `Frontend / Scaffolded app (typecheck and lint)` → `Check both apps on the oldest supported peer versions`
- Likely cause: Argument of type '"/_authenticated/$storeId/companies/"' is not assignable to parameter of type 'undefined'.

<details><summary>End of the job log</summary>

```
✗ 1 package is deprecated: tw-animate-css@1.4.0 (see "pnpm audit deprecations")
✗ 1 peer dependency has issues: @tanstack/react-router (see "pnpm peers check")
Packages awaiting approval:
  @tanstack/react-router  skills
Run "pnpm approve" to review the packages awaiting approval.
Done in 407ms using pnpm v12.26.0
$ tsc --noEmit
##[error]node_modules/.pnpm/@spree+dashboard@file+..+..+..+tarballs+spree-dashboard-6.1.1.tgz_fc02246111d4c7d145306_2802b13325f8b2b02886fc024b7135f4/node_modules/@spree/dashboard/src/components/spree/plugin-route-page.t…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining spree!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
