<!-- dark-draft: twbs/bootstrap -->
<!-- draft-state: ready -->
# Upstream issue draft: twbs/bootstrap

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/twbs/bootstrap/issues/new
- **Stars:** 175153 · **Generated:** 2026-12-07T12:45:08.988Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "JS Tests" workflow failing on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **JS Tests** workflow (`.github/workflows/js.yml`) on `main` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/twbs/bootstrap/actions/runs/47773706321 — dark (conclusion: `failure`), 2026-12-07 07:40 UTC
- Dark since: 2026-12-07 07:40 UTC (first run of the current streak)
- Job / step: `JS Tests` → `Run Coveralls`
- Likely cause: Hostname lookup for coveralls.io failed: Try again

<details><summary>End of the job log</summary>

```
⠀⠀⠙⢻⣿⣿⣿⣿⣿⡟⠋⠁⠀⠀ ⣿⣿⡇⠀ ⢸⣿⣿⠀⣸⣿⡟⠀⣿⣿⣾⡿⠁ ⣿⣿⠛⠛⠀⣿⣿⢿⣿⣏⠀⢀⣿⣿⣁⣿⣿⠀⣾⣿⡇⠀⢸⣿⡿⠀⠀⡀⠙⣿⣿⡆
⠀⠀⢠⣿⣿⣿⠿⣿⣿⣿⡄⠀⠀⠀ ⠙⢿⣿⣿⠇⠈⠿⣿⣿⡿⠋⠀⠀⢿⣿⡿⠁⠀⢸⣿⣿⣿⡇⢸⣿⣿⠀⣿⣿⣄⣾⣿⠛⠛⣿⣿⢠⣿⣿⣿ ⣼⣿⣿⣿ ⣿⣿⡿⠋⠀
⠀⢀⣾⠟⠋⠀⠀⠀⠙⠻⣷⡀⠀⠀
  v0.6.22
📄 Using coverage file: ./js/coverage/lcov.info
🚀 Posting coverage data to https://coveralls.io/api/v1/jobs
Hostname lookup for coveralls.io failed: Try again
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining bootstrap!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
