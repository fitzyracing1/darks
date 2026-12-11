<!-- dark-draft: ohmyzsh/ohmyzsh -->
<!-- draft-state: ready -->
# Upstream issue draft: ohmyzsh/ohmyzsh

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ohmyzsh/ohmyzsh/issues/new
- **Stars:** 191222 · **Generated:** 2026-12-11T06:53:18.257Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test and Deploy installer" workflow failing on master since 2026-12-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test and Deploy installer** workflow (`.github/workflows/installer.yml`) on `master` has been failing since 2026-12-02. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/ohmyzsh/ohmyzsh/actions/runs/46934947129 — dark (conclusion: `failure`), 2026-12-02 17:53 UTC
- Dark since: 2026-12-02 17:53 UTC (first run of the current streak)
- Job / step: `Deploy installer in install.ohmyz.sh` → `Install Vercel CLI`
- Likely cause: npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-02T17_54_27_293Z-debug-0.log

<details><summary>End of the job log</summary>

```
npm error     When set file: protocol dependencies will be packed and installed as
npm error
npm error
npm error aliases: clean-install, ic, install-clean, isntall-clean
npm error
npm error Run "npm help ci" for more info
npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-02T17_54_27_293Z-debug-0.log
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ohmyzsh!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
