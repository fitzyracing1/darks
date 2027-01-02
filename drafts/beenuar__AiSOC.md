<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 10256 · **Generated:** 2027-01-02T18:33:31.683Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "README · onramp gates" workflow failing on main since 2027-01-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **README · onramp gates** workflow (`.github/workflows/readme-gates.yml`) on `main` has been failing since 2027-01-02. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/53258530020 — dark (conclusion: `failure`), 2027-01-02 06:11 UTC
- Dark since: 2027-01-02 06:11 UTC (first run of the current streak)
- Job / step: `README · static gates (line-count, packages, demo assets, figures)` → `Run scripts/readme_gates.py`
- Likely cause: FAIL [readme-line-count] README has 256 lines; budget is 250. Move detail to apps/docs/ or RELEASES.md.

<details><summary>End of the job log</summary>

```
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
03de9090db117d3099a9010b5f67d1c4b0281a05
Successfully set up CPython (3.11.18)
.......................                                                  [100%]
23 passed in 0.43s
FAIL [readme-line-count] README has 256 lines; budget is 250. Move detail to apps/docs/ or RELEASES.md.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
