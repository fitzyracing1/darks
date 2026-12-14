<!-- dark-draft: LNPANDY/NX2Apple -->
<!-- draft-state: ready -->
# Upstream issue draft: LNPANDY/NX2Apple

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/LNPANDY/NX2Apple/issues/new
- **Stars:** 10179 · **Generated:** 2026-12-14T18:42:08.876Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sync upstream" workflow failing on main since 2026-12-13
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sync upstream** workflow (`.github/workflows/sync-upstream.yml`) on `main` has been failing since 2026-12-13. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/LNPANDY/NX2Apple/actions/runs/49166769522 — dark (conclusion: `failure`), 2026-12-13 21:33 UTC
- Dark since: 2026-12-13 21:33 UTC (first run of the current streak)
- Job / step: `sync` → `Check the patch queue`
- Likely cause: Coverage assertion failed for serial: missing XCTest 'Selected tests'/'All tests' summary line (parsed 2 cases)

<details><summary>End of the job log</summary>

```
1 of 1 file(s) have problems. The rules are in RELEASING.md, "Release notes".
build: wrote /var/folders/jn/h2s6tv791h76hrvb66f711gm0000gn/T/tmprmkj6orc/out.md (previous tag v1.0.0)
build: wrote /var/folders/jn/h2s6tv791h76hrvb66f711gm0000gn/T/tmpzuz06bzj/out.md (previous tag none)
build: wrote /var/folders/jn/h2s6tv791h76hrvb66f711gm0000gn/T/tmp5sg6n0vk/out.md (previous tag v1.0.0)
/var/folders/jn/h2s6tv791h76hrvb66f711gm0000gn/T/tmpw6i1er8h/v1.2.3.md: ok
/var/folders/jn/h2s6tv791h76hrvb66f711gm0000gn/T/tmpw6i1er8h/v1.2.3.md: ok
/var/folders/jn/h2s6tv791h76hrvb66f711gm0000gn/T/tmpw6i1er8h/v1.2.4.md:29: no emojis, pictograms or symbols (found 🚀 U+1F680, a symbol or pictogram)
##[error]no emojis, pictograms or symbols (found 🚀 U+1F680, a symbol or pictogram)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining NX2Apple!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
