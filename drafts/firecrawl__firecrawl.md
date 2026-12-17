<!-- dark-draft: firecrawl/firecrawl -->
<!-- draft-state: ready -->
# Upstream issue draft: firecrawl/firecrawl

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/firecrawl/firecrawl/issues/new
- **Stars:** 221177 · **Generated:** 2026-12-17T06:42:03.659Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Audit NPM Packages (`.github/workflows/npm-audit.yml`): [issue #5739](https://github.com/firecrawl/firecrawl/issues/5739) "npm-audit-claude-remediation: an LLM agent with repo write scope receives unfiltered npm-registry text as its prompt"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Publish Python SDK" workflow getting cancelled on main since 2026-12-16
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Publish Python SDK** workflow (`.github/workflows/publish-python-sdk.yml`) on `main` has been getting cancelled since 2026-12-16. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/firecrawl/firecrawl/actions/runs/49930519388 — dark (conclusion: `cancelled`), 2026-12-16 23:20 UTC
- Dark since: 2026-12-16 23:20 UTC (first run of the current streak)
- Job / step: `Publish to PyPI`
- Likely cause: run cancelled in job "Publish to PyPI"

If this is already known or expected, feel free to close. Thanks for maintaining firecrawl!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
