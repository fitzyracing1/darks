<!-- dark-draft: Ray-lea/Argus -->
<!-- draft-state: ready -->
# Upstream issue draft: Ray-lea/Argus

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Ray-lea/Argus/issues/new
- **Stars:** 12193 · **Generated:** 2026-12-10T12:49:41.247Z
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

- Latest run on `main`: https://github.com/Ray-lea/Argus/actions/runs/48498266505 — dark (conclusion: `failure`), 2026-12-10 07:44 UTC
- Dark since: 2026-11-27 01:50 UTC (first run of the current streak)
- Job / step: `External links` → `Check external links`
- Likely cause: * [404] <https://argustask.com/en/docs/> (at 192:48) | Error (cached)

<details><summary>End of the job log</summary>

```
### Errors in readme/README.ko.md
* [404] <https://argustask.com/en/docs/> (at 192:22) | Rejected status code: 404 Not Found
### Errors in readme/README.pt-BR.md
* [404] <https://argustask.com/en/docs/> (at 192:52) | Error (cached)
### Errors in readme/README.ru.md
* [404] <https://argustask.com/en/docs/> (at 192:48) | Error (cached)
##[notice]Summary report available at: https://github.com/Ray-lea/Argus/actions/runs/48498266505#summary-148985886057
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Argus!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
