<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 34409 · **Generated:** 2026-12-23T18:36:51.411Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/51404653622 — dark (conclusion: `cancelled`), 2026-12-23 18:17 UTC
- Dark since: 2026-12-23 06:05 UTC (first run of the current streak)
- Job / step: `windows-standard-check` → `Check standard Windows dependency path`
- Likely cause: Canceling since a higher priority waiting request for CI-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    Checking os_pipe v1.2.3
    Checking float-ord v0.3.2
    Checking minisign-verify v0.2.5
    Checking grep v0.3.2
    Checking ignore v0.4.32
    Checking tauri-plugin-single-instance v2.4.3 (D:\a\***\***\vendor\tauri-plugin-single-instance)
    Checking sys-locale v0.3.2
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
