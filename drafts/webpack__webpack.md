<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66006 · **Generated:** 2026-12-17T00:49:18.339Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Documentation Links" workflow failing on main since 2026-12-16
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Documentation Links** workflow (`.github/workflows/docs-links.yml`) on `main` has been failing since 2026-12-16. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/49861455777 — dark (conclusion: `failure`), 2026-12-16 17:37 UTC
- Dark since: 2026-12-16 17:37 UTC (first run of the current streak)
- Job / step: `docs-links` → `Check documentation links`
- Likely cause: README.md:740:4: ERROR HTTP 404: https://opencollective.com/webpack/backer/84/website?requireActive=false

<details><summary>End of the job log</summary>

```
README.md:756:4: WARN HTTP 429: https://opencollective.com/webpack/backer/100/website?requireActive=false
  href="https://opencollective.com/webpack/backer/100/website?requireActive=false"
README.md:778:1: WARN HTTP 403: https://npmjs.com/package/webpack
  [npm-url]: https://npmjs.com/package/webpack
Checked 122 documents, 988 links, 660 unique HTTP URLs: 1 broken, 79 unverified.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
