<!-- dark-draft: storytold/wordcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/wordcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/wordcraft/issues/new
- **Stars:** 18911 · **Generated:** 2026-12-03T12:53:43.056Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Release" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Release** workflow (`.github/workflows/release.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/storytold/wordcraft/actions/runs/47026383978 — dark (conclusion: `failure`), 2026-12-03 03:16 UTC
- Dark since: 2026-12-03 03:16 UTC (first run of the current streak)
- Job / step: `release / Linux riscv64` → `Build and package (deb, rpm, tar.gz)`
- Likely cause: /home/runner/work/wordcraft/wordcraft/target/linux-package/root/usr/bin/wordcraft-cli: 1: Syntax error: word unexpected (expecting ")")

<details><summary>End of the job log</summary>

```
✔ Validation was successful.
wrote /home/runner/work/wordcraft/wordcraft/dist/release/wordcraft-0.18.1-linux-riscv64.tar.gz
using deb packager...
created package: /home/runner/work/wordcraft/wordcraft/dist/release/wordcraft-0.18.1-linux-riscv64.deb
using rpm packager...
created package: /home/runner/work/wordcraft/wordcraft/dist/release/wordcraft-0.18.1-linux-riscv64.rpm
/home/runner/work/wordcraft/wordcraft/target/linux-package/root/usr/bin/wordcraft-cli: 1: Syntax error: word unexpected (expecting ")")
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining wordcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
