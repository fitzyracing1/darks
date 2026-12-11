<!-- dark-draft: vercel-labs/ui -->
<!-- draft-state: ready -->
# Upstream issue draft: vercel-labs/ui

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/vercel-labs/ui/issues/new
- **Stars:** 8901 · **Generated:** 2026-12-11T01:00:55.349Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Nightly" workflow failing on main since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Nightly** workflow (`.github/workflows/nightly.yml`) on `main` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/vercel-labs/ui/actions/runs/48461158356 — dark (conclusion: `failure`), 2026-12-10 03:01 UTC
- Dark since: 2026-12-08 03:01 UTC (first run of the current streak)
- Job / step: `WebKit and Firefox / Docs tests` → `Run docs tests`
- Likely cause: 4) docs/core/mobile.spec.ts:47:1 › bind viewport: the console follows the keyboard as it opens and closes (tests/docs/core/mobile.spec.ts:65)

<details><summary>End of the job log</summary>

```
[WebServer]     ./apps/docs/components/component-example.tsx
[WebServer]     ./apps/docs/components/mdx.tsx
[WebServer]     ./apps/docs/app/for/[framework]/docs/page.tsx
[WebServer]
[WebServer]
Running 1073 tests using 2 workers
·····················×···×·
##[error]  1) docs/alert-dialog.spec.ts:162:3 › an async action keeps the dialog open until it settles in vue
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ui!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
