<!-- dark-draft: tonhowtf/omniget -->
<!-- draft-state: ready -->
# Upstream issue draft: tonhowtf/omniget

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tonhowtf/omniget/issues/new
- **Stars:** 14835 · **Generated:** 2026-12-03T18:47:38.098Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Security", "dead-code")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Security (`.github/workflows/security.yml`)

- Latest run on `main`: https://github.com/tonhowtf/omniget/actions/runs/46368232982 — dark (conclusion: `failure`), 2026-11-30 06:42 UTC
- Dark since: 2026-11-23 06:40 UTC (first run of the current streak)
- Job / step: `RustSec advisories (cargo-deny)` → `Run EmbarkStudios/cargo-deny-action@17aeb3c839e42274e2b8adf721c8c65edfdc74dd`
- Likely cause: advisories FAILED

<details><summary>End of the job log</summary>

```
      │   │   └── wacore-noise v0.7.0
      │   │       └── wacore v0.7.0 (*)
      │   ├── wacore-noise v0.7.0 (*)
      │   └── whatsapp-rust v0.7.0 (*)
      └── ssh-cipher v0.3.0
          └── ssh-key v0.7.0-rc.12
              └── russh v0.65.4 (*)
advisories FAILED
```

</details>

### dead-code (`.github/workflows/dead-code.yml`)

- Latest run on `main`: https://github.com/tonhowtf/omniget/actions/runs/46389243390 — dark (conclusion: `failure`), 2026-11-30 09:18 UTC
- Dark since: 2026-11-23 09:17 UTC (first run of the current streak)
- Job / step: `scan` → `Unused files and dependencies (knip)`
- Likely cause: src/lib/icons/errors.test.ts

<details><summary>End of the job log</summary>

```
src/lib/superpowers/pins.test.ts
src/lib/superpowers/search.test.ts
src/lib/test-dom.ts
src/lib/transfer/helpers.test.ts
src/lib/tube/dash.test.ts
src/routes/(windows)/_kitchen-sink/page.test.ts
 ELIFECYCLE  Command failed with exit code 2.
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining omniget!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
