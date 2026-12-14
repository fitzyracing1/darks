<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 14376 · **Generated:** 2026-12-14T01:04:23.517Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49149877033 — dark (conclusion: `cancelled`), 2026-12-13 18:55 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Rust (macos-latest)` → `Run cargo nextest run --workspace --no-fail-fast`
- Likely cause: The job has exceeded the maximum execution time of 1h15m0s

<details><summary>End of the job log</summary>

```
        PASS [   0.463s] (3738/9270) ide-host::integration attached_excludes::attached_projects_keep_their_own_excluded_folders
        PASS [   0.189s] (3739/9270) ide-host::integration attached_excludes::mark_directory_as_excluded_writes_the_attached_projects_settings
        PASS [   0.346s] (3740/9270) ide-host::integration attached_excludes::explicit_directory_search_enters_only_the_selected_exclusion
        PASS [   0.065s] (3741/9270) ide-host::integration binary_args::an_array_of_numbers_is_not_accepted_as_bytes
        PASS [   0.144s] (3742/9270) ide-host::integration close_project::closing_a_project_closes_its_terminals_and_keeps_other_windows
        PASS [   0.149s] (3743/9270) ide-host::integration close_project::closing_a_project_frees_its_documents
        PASS [   0.361s] (3744/9270) ide-host::integration binary_args::file_bytes_cross_the_protocol_as_base64
##[error]The operation was canceled.
```

</details>

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49145555711 — dark (conclusion: `failure`), 2026-12-13 18:14 UTC
- Dark since: 2026-12-13 18:14 UTC (first run of the current streak)
- Job / step: `release / binaries / Build (Linux arm64)`
- Likely cause: The hosted runner lost communication with the server. Anything in your workflow that terminates the runner process, starves it for CPU/Memory, or blocks its network access can cause this error.

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
