<!-- dark-draft: clash-verge-rev/clash-verge-rev -->
<!-- draft-state: ready -->
# Upstream issue draft: clash-verge-rev/clash-verge-rev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/clash-verge-rev/clash-verge-rev/issues/new
- **Stars:** 169381 · **Generated:** 2026-12-31T18:36:31.521Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Auto Build" workflow failing on dev since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Auto Build** workflow (`.github/workflows/autobuild.yml`) on `dev` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/clash-verge-rev/clash-verge-rev/actions/runs/52944281065 — dark (conclusion: `failure`), 2026-12-31 10:01 UTC
- Dark since: 2026-12-30 22:01 UTC (first run of the current streak)
- Job / step: `Autobuild ARM Linux (ubuntu-22.04, aarch64-unknown-linux-gnu, arm64)` → `Setup for linux`
- Likely cause: E: Unable to correct problems, you have held broken packages.

<details><summary>End of the job log</summary>

```
or been moved out of Incoming.
The following information may help to resolve the situation:
The following packages have unmet dependencies:
 libc6-dev:arm64 : Depends: libtirpc-dev:arm64 but it is not going to be installed
 libnsl-dev:arm64 : Depends: libnsl2:arm64 (= 1.3.0-2build2) but it is not installable
                    Depends: libtirpc-dev:arm64 but it is not going to be installed
E: Unable to correct problems, you have held broken packages.
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining clash-verge-rev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
