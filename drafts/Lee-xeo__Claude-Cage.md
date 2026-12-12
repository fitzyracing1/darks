<!-- dark-draft: Lee-xeo/Claude-Cage -->
<!-- draft-state: ready -->
# Upstream issue draft: Lee-xeo/Claude-Cage

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Lee-xeo/Claude-Cage/issues/new
- **Stars:** 11468 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Three-platform checks and test packages" workflow failing on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Three-platform checks and test packages** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Lee-xeo/Claude-Cage/actions/runs/48460156449 — dark (conclusion: `failure`), 2026-12-10 02:53 UTC
- Dark since: 2026-12-09 16:00 UTC (first run of the current streak)
- Job / step: `macos-intel / checks` → `Install Intel runtime build dependencies`
- Likely cause: The 'brew link' step did not complete successfully

<details><summary>End of the job log</summary>

```
==> make frameworkinstallextras PYTHONAPPSDIR=/usr/local/Cellar/python@3.15/3.15
==> /usr/local/Cellar/python@3.15/3.15.2/bin/python3.15 -m venv /private/tmp/s-r
==> /private/tmp/s-r13qJtSx/pythonA3.15-20261210-98561-1xqlnw/Python-3.15.2/whl_
==> /private/tmp/s-r13qJtSx/pythonA3.15-20261210-98561-1xqlnw/Python-3.15.2/whl_
==> /usr/local/Cellar/python@3.15/3.15.2/bin/python3.15 -Im ensurepip
==> /usr/local/Cellar/python@3.15/3.15.2/bin/python3.15 -Im pip install -v --no-
The formula built, but is not symlinked into /usr/local
##[error]The `brew link` step did not complete successfully
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Claude-Cage!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
