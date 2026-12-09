<!-- dark-draft: Lee-xeo/Claude-Cage -->
<!-- draft-state: ready -->
# Upstream issue draft: Lee-xeo/Claude-Cage

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Lee-xeo/Claude-Cage/issues/new
- **Stars:** 11013 · **Generated:** 2026-12-09T18:39:51.195Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Three-platform checks and test packages" workflow getting cancelled on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Three-platform checks and test packages** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Lee-xeo/Claude-Cage/actions/runs/48343544241 — dark (conclusion: `cancelled`), 2026-12-09 16:00 UTC
- Dark since: 2026-12-09 16:00 UTC (first run of the current streak)
- Job / step: `macos-intel / checks` → `Install Intel runtime build dependencies`
- Likely cause: The job has exceeded the maximum execution time of 1h15m0s

<details><summary>End of the job log</summary>

```
==> make install PYTHONAPPSDIR=/usr/local/Cellar/python@3.15/3.15.2
==> make frameworkinstallextras PYTHONAPPSDIR=/usr/local/Cellar/python@3.15/3.15
==> /usr/local/Cellar/python@3.15/3.15.2/bin/python3.15 -m venv /private/tmp/s-X
==> /private/tmp/s-Xqkadgee/pythonA3.15-20261209-99036-tx5ifl/Python-3.15.2/whl_
==> /private/tmp/s-Xqkadgee/pythonA3.15-20261209-99036-tx5ifl/Python-3.15.2/whl_
==> /usr/local/Cellar/python@3.15/3.15.2/bin/python3.15 -Im ensurepip
==> /usr/local/Cellar/python@3.15/3.15.2/bin/python3.15 -Im pip install -v --no-
##[error]The `brew link` step did not complete successfully
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Claude-Cage!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
