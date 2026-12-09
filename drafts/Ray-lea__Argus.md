<!-- dark-draft: Ray-lea/Argus -->
<!-- draft-state: ready -->
# Upstream issue draft: Ray-lea/Argus

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Ray-lea/Argus/issues/new
- **Stars:** 9572 · **Generated:** 2026-12-09T00:54:53.033Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Package", "Nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Package (`.github/workflows/package.yml`)

- Latest run on `main`: https://github.com/Ray-lea/Argus/actions/runs/45338913738 — dark (conclusion: `failure`), 2026-11-24 06:13 UTC
- Dark since: 2026-11-24 06:13 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/Ray-lea/Argus/actions/runs/47999936848 — dark (conclusion: `failure`), 2026-12-08 06:09 UTC
- Dark since: 2026-11-27 01:50 UTC (first run of the current streak)
- Job / step: `External links` → `Check external links`
- Likely cause: * [ERROR] <error:> (at 37:48) | Cannot resolve root-relative link '/docs/guide/settings/updates.md#加速代理与签名校验': To resolve root-relative links in local files, provide a root dir

<details><summary>End of the job log</summary>

```
* [ERROR] <error:> (at 49:20) | Cannot resolve root-relative link '/docs/development/release.md#提交信息': To resolve root-relative links in local files, provide a root dir
* [ERROR] <error:> (at 53:35) | Cannot resolve root-relative link '/docs/development/i18n.md': To resolve root-relative links in local files, provide a root dir
* [ERROR] <error:> (at 63:19) | Cannot resolve root-relative link '/LICENSE': To resolve root-relative links in local files, provide a root dir
### Errors in .github/SECURITY.md
* [ERROR] <error:> (at 36:49) | Cannot resolve root-relative link '/docs/architecture/privileged-service.md': To resolve root-relative links in local files, provide a root dir
* [ERROR] <error:> (at 37:48) | Cannot resolve root-relative link '/docs/guide/settings/updates.md#加速代理与签名校验': To resolve root-relative links in local files, provide a root dir
##[notice]Summary report available at: https://github.com/Ray-lea/Argus/actions/runs/47999936848#summary-147252341311
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Argus!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
