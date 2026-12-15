<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169850 · **Generated:** 2026-12-15T12:46:19.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: "PR CI" workflow failing on main since 2026-12-15
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **PR CI** workflow (`.github/workflows/pr-ci-caller.yml`) on `main` has been failing since 2026-12-15. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49521473268 — dark (conclusion: `failure`), 2026-12-15 10:42 UTC
- Dark since: 2026-12-15 10:42 UTC (first run of the current streak)
- Job / step: `pr-ci / Check repository consistency` → `Check repository consistency`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
Copied code consistency
$ python utils/check_copies.py
OK (4.19s)
Modular file conversions
$ python utils/check_modular_conversion.py
You are developing on the main branch. We cannot identify the list of changed
files and will have to check all files. This may take a while.
##[error]Error: failed to run script step: Error: exec stream closed before the command reported an exit status
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
