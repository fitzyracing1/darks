<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 14770 · **Generated:** 2026-12-07T06:57:43.839Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/47692724917 — dark (conclusion: `cancelled`), 2026-12-06 19:38 UTC
- Dark since: 2026-12-06 11:32 UTC (first run of the current streak)
- Job / step: `check` → `Run cargo test`
- Likely cause: The run was canceled by @erkamyaman.

<details><summary>End of the job log</summary>

```
test c_cli_records_and_replays ... ok
test drift_finds_upstream_changes_and_new_examples ... ok
test drift_lists_an_edited_or_removed_recording_apart_from_upstream_changes ... ok
test drift_prints_singular_case_for_one_case_recording ... ok
test csharp_cli_records_and_replays ... ok
test c_cli_lifts_to_pure_rust has been running for over 60 seconds
test csharp_cli_lifts_to_pure_rust has been running for over 60 seconds
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
