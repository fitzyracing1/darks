<!-- dark-draft: firecrawl/firecrawl -->
<!-- draft-state: ready -->
# Upstream issue draft: firecrawl/firecrawl

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/firecrawl/firecrawl/issues/new
- **Stars:** 214751 · **Generated:** 2026-12-02T06:59:43.589Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Audit NPM Packages (`.github/workflows/npm-audit.yml`): [issue #5739](https://github.com/firecrawl/firecrawl/issues/5739) "npm-audit-claude-remediation: an LLM agent with repo write scope receives unfiltered npm-registry text as its prompt"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("Publish JS SDK", "Publish Java SDK", "Publish Go SDK", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish JS SDK (`.github/workflows/publish-js-sdk.yml`)

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/46513660767 — dark (conclusion: `cancelled`), 2026-11-30 21:09 UTC
- Dark since: 2026-11-30 21:09 UTC (first run of the current streak)
- Job / step: `Publish`
- Likely cause: run cancelled in job "Publish"

### Publish Java SDK (`.github/workflows/publish-java-sdk.yml`)

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/46513661176 — dark (conclusion: `cancelled`), 2026-11-30 21:09 UTC
- Dark since: 2026-11-30 21:09 UTC (first run of the current streak)
- Job / step: `Publish to Maven Central`
- Likely cause: run cancelled in job "Publish to Maven Central"

### Publish Go SDK (`.github/workflows/publish-go-sdk.yml`)

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/46513661050 — dark (conclusion: `cancelled`), 2026-11-30 21:09 UTC
- Dark since: 2026-11-30 21:09 UTC (first run of the current streak)
- Job / step: `Tag and index on pkg.go.dev`
- Likely cause: run cancelled in job "Tag and index on pkg.go.dev"

### Publish PHP SDK (`.github/workflows/publish-php-sdk.yml`)

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/46513661096 — dark (conclusion: `cancelled`), 2026-11-30 21:09 UTC
- Dark since: 2026-11-30 21:09 UTC (first run of the current streak)
- Job / step: `Publish to Packagist`
- Likely cause: run cancelled in job "Publish to Packagist"

### Publish Ruby SDK (`.github/workflows/publish-ruby-sdk.yml`)

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/46513661041 — dark (conclusion: `cancelled`), 2026-11-30 21:09 UTC
- Dark since: 2026-11-30 21:09 UTC (first run of the current streak)
- Job / step: `Publish to RubyGems`
- Likely cause: run cancelled in job "Publish to RubyGems"

If this is already known or expected, feel free to close. Thanks for maintaining firecrawl!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
