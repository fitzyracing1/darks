<!-- dark-draft: storytold/craft-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/craft-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/craft-anything/issues/new
- **Stars:** 49970 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/storytold/craft-anything/actions/runs/47835820975 — dark (conclusion: `failure`), 2026-12-07 13:55 UTC
- Dark since: 2026-12-07 12:12 UTC (first run of the current streak)
- Job / step: `gate / gate (ubuntu-24.04)` → `Gate`
- Likely cause: et: 1117 lookup keys checked, 1 missing, 178 awaiting translation (1539 catalog entries)

<details><summary>End of the job log</summary>

```
es: 1117 lookup keys checked, 1 missing, 178 awaiting translation (1539 catalog entries)
it: 1117 lookup keys checked, 1 missing, 178 awaiting translation (1539 catalog entries)
vi: 1117 lookup keys checked, 1 missing, 178 awaiting translation (1539 catalog entries)
pt-br: 1117 lookup keys checked, 1 missing, 178 awaiting translation (1539 catalog entries)
tr: 1117 lookup keys checked, 1 missing, 178 awaiting translation (1539 catalog entries)
th: 1117 lookup keys checked, 1 missing, 178 awaiting translation (1539 catalog entries)
et: 1117 lookup keys checked, 1 missing, 178 awaiting translation (1539 catalog entries)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining craft-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
