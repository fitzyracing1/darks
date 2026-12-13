<!-- dark-draft: firecrawl/firecrawl -->
<!-- draft-state: ready -->
# Upstream issue draft: firecrawl/firecrawl

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/firecrawl/firecrawl/issues/new
- **Stars:** 219920 · **Generated:** 2026-12-13T12:43:40.955Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Publish Go SDK" workflow getting cancelled on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Publish Go SDK** workflow (`.github/workflows/publish-go-sdk.yml`) on `main` has been getting cancelled since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/49044938081 — dark (conclusion: `cancelled`), 2026-12-13 00:18 UTC
- Dark since: 2026-12-09 21:19 UTC (first run of the current streak)
- Job / step: `Tag and index on pkg.go.dev`
- Likely cause: run cancelled in job "Tag and index on pkg.go.dev"

If this is already known or expected, feel free to close. Thanks for maintaining firecrawl!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
