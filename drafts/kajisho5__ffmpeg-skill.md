<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 20044 · **Generated:** 2027-01-01T18:36:02.392Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "tests" workflow failing on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **tests** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/53170999496 — dark (conclusion: `failure`), 2027-01-01 17:09 UTC
- Dark since: 2027-01-01 17:09 UTC (first run of the current streak)
- Job / step: `checks (changed)` → `Run python .github/scripts/once.py run changed mcp stale issues graders npm`
- Likely cause: ok    #892 #889     20 fps, 32 colours, no dither; refused with another preset

<details><summary>End of the job log</summary>

```
ok    setup
ok    an exit code comes through
ok    the licences are in the package
ok    and in what GitHub offers
9.4 MB with one system's program; the starter takes 30 ms
  84 s
did not pass: changed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
