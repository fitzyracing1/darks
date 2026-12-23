<!-- dark-draft: walidboulanouar/freefall -->
<!-- draft-state: ready -->
# Upstream issue draft: walidboulanouar/freefall

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/walidboulanouar/freefall/issues/new
- **Stars:** 40199 · **Generated:** 2026-12-23T00:49:30.775Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-22
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-22. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/walidboulanouar/freefall/actions/runs/51204317551 — dark (conclusion: `failure`), 2026-12-23 00:05 UTC
- Dark since: 2026-12-22 21:45 UTC (first run of the current streak)
- Job / step: `python-ubuntu` → `Tests with coverage (floor on macOS)`
- Likely cause: Timeout (0:02:00)!

<details><summary>End of the job log</summary>

```
  File "/home/runner/work/freefall/freefall/.venv/lib/python3.12/site-packages/coverage/cmdline.py", line 873 in command_line
  File "/home/runner/work/freefall/freefall/.venv/lib/python3.12/site-packages/coverage/cmdline.py", line 1175 in main
  File "/home/runner/work/freefall/freefall/.venv/lib/python3.12/site-packages/coverage/__main__.py", line 12 in <module>
  File "<frozen runpy>", line 88 in _run_code
  File "<frozen runpy>", line 198 in _run_module_as_main
make: *** [Makefile:237: ci-python] Error 1
...............
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining freefall!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
