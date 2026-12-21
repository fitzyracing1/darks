<!-- dark-draft: oraios/serena -->
<!-- draft-state: ready -->
# Upstream issue draft: oraios/serena

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/oraios/serena/issues/new
- **Stars:** 32426 · **Generated:** 2026-12-21T18:37:09.029Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/pytest.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/oraios/serena/actions/runs/50859596918 — dark (conclusion: `failure`), 2026-12-21 17:36 UTC
- Dark since: 2026-12-14 14:28 UTC (first run of the current streak)
- Job / step: `native (windows-latest)` → `Install Free Pascal Compiler`
- Likely cause: D:\a\_temp\2fe1066a-b096-4b56-bea8-6ad131bee773.sh: line 35: unzip: command not found

<details><summary>End of the job log</summary>

```
  0      0   0      0   0      0      0      0                              0
  0      0   0      0   0      0      0      0                              0
  0      0   0      0   0      0      0      0                              0
100 86.33M 100 86.33M   0      0 165.4M      0                              0
100 86.33M 100 86.33M   0      0 165.4M      0                              0
100 86.33M 100 86.33M   0      0 165.4M      0                              0
D:\a\_temp\2fe1066a-b096-4b56-bea8-6ad131bee773.sh: line 35: unzip: command not found
##[error]Process completed with exit code 127.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining serena!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
