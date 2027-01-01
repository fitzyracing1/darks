<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 33112 · **Generated:** 2027-01-01T06:43:25.223Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "ci" workflow failing on dev since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **ci** workflow (`.github/workflows/ci.yml`) on `dev` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/53100903885 — dark (conclusion: `failure`), 2027-01-01 06:30 UTC
- Dark since: 2027-01-01 05:22 UTC (first run of the current streak)
- Job / step: `compiler-tests (Stage-1 runs PR tests, Linux 2/4)` → `PR-touched compiler and std tests`
- Likely cause: 6146 ms  blood.drive.portable verdict I/O end-to-end export, restore, shadow, revocation, and --failed refusal

<details><summary>End of the job log</summary>

```
   8648 ms  blood.drive.e2e #700: generic recursive structs and enums pass check
   6387 ms  blood.drive.K2 dirty cohort: multi-helper parity, depth-skewed errors, fail-fast, and SCC fallback
   6146 ms  blood.drive.portable verdict I/O end-to-end export, restore, shadow, revocation, and --failed refusal
   4843 ms  blood.drive.root-scoped build and check validate uncalled witness impls and unexpanded derive stubs
   4384 ms  blood.drive.full-stage fallback after staged-only checkout seals StdPrefix and keeps --frozen read-only
   4218 ms  std.tasks.parallel maps and mutable chunks borrow a frozen record only until join
   3736 ms  blood.drive.pkg cli: update --dry-run reports requested capability, ffi, callback, and transitive via diffs
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining blood!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
