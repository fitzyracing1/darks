<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66025 · **Generated:** 2026-12-28T18:38:22.469Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Github Actions" workflow failing on main since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Github Actions** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/52340158777 — dark (conclusion: `failure`), 2026-12-28 16:46 UTC
- Dark since: 2026-12-28 06:35 UTC (first run of the current streak)
- Job / step: `lint` → `Run yarn lint`
- Likely cause: Expected { after 'if' condition (lib/output/ManifestPlugin.js:302)

<details><summary>End of the job log</summary>

```
lib/javascript/data.js is up to date
lib/javascript/syntax-printer-data.js is up to date
lib/javascript/parse-error-codes.js is up to date
lib/javascript/field-goals.js is up to date
43 of 43 schemas derive from their sources, 43 byte for byte.
$ yarn lint:code
/home/runner/work/webpack/webpack/lib/output/ManifestPlugin.js
##[error]  302:9  error  Expected { after 'if' condition  curly
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
