<!-- dark-draft: rokartur/rscode -->
<!-- draft-state: ready -->
# Upstream issue draft: rokartur/rscode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rokartur/rscode/issues/new
- **Stars:** 16785 · **Generated:** 2026-12-29T06:46:10.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Publish Extensions", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Extensions (`.github/workflows/publish-extensions.yml`)

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/52216465032 — dark (conclusion: `skipped`), 2026-12-28 03:23 UTC
- Dark since: 2026-12-28 03:23 UTC (first run of the current streak)
- Likely cause: run skipped

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/52441889786 — dark (conclusion: `failure`), 2026-12-29 03:33 UTC
- Dark since: 2026-12-29 00:02 UTC (first run of the current streak)
- Job / step: `SAFETY comments (linux x64)` → `Run cargo clippy --workspace --all-targets --locked -- -D warnings`
- Likely cause: warning: build failed, waiting for other jobs to finish...

<details><summary>End of the job log</summary>

```
1308 | pub fn search(
     |        ^^^^^^
     |
     = note: `-D dead-code` implied by `-D warnings`
     = help: to override `-D warnings` add `#[expect(dead_code)]` or `#[allow(dead_code)]`
error: could not compile `app` (bin "rscode") due to 1 previous error
warning: build failed, waiting for other jobs to finish...
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rscode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
