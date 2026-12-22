<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 17940 · **Generated:** 2026-12-22T06:43:13.671Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Published documentation agent checks")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/50917206338 — dark (conclusion: `failure`), 2026-12-21 22:42 UTC
- Dark since: 2026-12-18 15:28 UTC (first run of the current streak)
- Job / step: `macos` → `Run cargo test`
- Likely cause: test result: FAILED. 6 passed; 2 failed; 0 ignored; 0 measured; 0 filtered out; finished in 35.03s

<details><summary>End of the job log</summary>

```
---- another_time_format_is_caught_when_the_original_reads_it_back stdout ----
thread 'another_time_format_is_caught_when_the_original_reads_it_back' (375703) panicked at tests/app_handoff.rs:231:5:
{"build":["python3","format.py"],"states":3,"writers_failed":["fail"],"readers":1,"pairs_found":3,"pairs":3,"build_pairs":3,"reads_tried":21,"reads_possible":21,"unstable":0,"rollback_pairs":3,"build_reads_original":[],…
failures:
    a_build_that_cannot_write_a_second_time_does_not_pass
    another_time_format_is_caught_when_the_original_reads_it_back
test result: FAILED. 6 passed; 2 failed; 0 ignored; 0 measured; 0 filtered out; finished in 35.03s
##[error]Process completed with exit code 101.
```

</details>

### Published documentation agent checks (`.github/workflows/public-agent-checks.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/50979735190 — dark (conclusion: `failure`), 2026-12-22 05:18 UTC
- Dark since: 2026-12-21 05:19 UTC (first run of the current streak)
- Job / step: `verify` → `Run node website/scripts/agents/check-a2a.mjs https://rustanything.ai`
- Likely cause: expected: 200,

<details><summary>End of the job log</summary>

```
  code: 'ERR_ASSERTION',
  actual: 429,
  expected: 200,
  operator: 'strictEqual',
  diff: 'simple'
}
Node.js v24.24.0
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
