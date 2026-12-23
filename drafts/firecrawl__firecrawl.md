<!-- dark-draft: firecrawl/firecrawl -->
<!-- draft-state: ready -->
# Upstream issue draft: firecrawl/firecrawl

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/firecrawl/firecrawl/issues/new
- **Stars:** 223208 · **Generated:** 2026-12-23T06:44:08.805Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Audit NPM Packages (`.github/workflows/npm-audit.yml`): [issue #5739](https://github.com/firecrawl/firecrawl/issues/5739) "npm-audit-claude-remediation: an LLM agent with repo write scope receives unfiltered npm-registry text as its prompt"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Publish PHP SDK" workflow getting cancelled on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Publish PHP SDK** workflow (`.github/workflows/publish-php-sdk.yml`) on `main` has been getting cancelled since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/50097590727 — dark (conclusion: `cancelled`), 2026-12-17 16:11 UTC
- Dark since: 2026-12-17 16:11 UTC (first run of the current streak)
- Job / step: `Publish to Packagist`
- Likely cause: run cancelled in job "Publish to Packagist"

If this is already known or expected, feel free to close. Thanks for maintaining firecrawl!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
