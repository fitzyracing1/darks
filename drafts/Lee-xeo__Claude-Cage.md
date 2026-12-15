<!-- dark-draft: Lee-xeo/Claude-Cage -->
<!-- draft-state: ready -->
# Upstream issue draft: Lee-xeo/Claude-Cage

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Lee-xeo/Claude-Cage/issues/new
- **Stars:** 11718 · **Generated:** 2026-12-15T06:52:27.288Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Website and public releases" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Website and public releases** workflow (`.github/workflows/www.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Lee-xeo/Claude-Cage/actions/runs/49332023118 — dark (conclusion: `failure`), 2026-12-14 16:14 UTC
- Dark since: 2026-12-14 16:14 UTC (first run of the current streak)
- Job / step: `build` → `Run ./.github/actions/build-website`
- Likely cause: Public download failed: HTTP 403 (/repos/Lee-xeo/Claude-Cage/releases)

<details><summary>End of the job log</summary>

```
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 135.390701
##[end-action id=__self.__run_4;outcome=success;conclusion=success;duration_ms=170]
##[start-action display=Resolve the public download version;id=__self.__run_5]
Public download failed: HTTP 403 (/repos/Lee-xeo/Claude-Cage/releases)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Claude-Cage!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
