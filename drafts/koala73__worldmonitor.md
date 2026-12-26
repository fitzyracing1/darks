<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 96210 · **Generated:** 2026-12-26T06:41:59.733Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("LLM Error Monitor", "Feed Validation")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### LLM Error Monitor (`.github/workflows/llm-error-monitor.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/51896816300 — dark (conclusion: `failure`), 2026-12-26 04:28 UTC
- Dark since: 2026-12-25 12:32 UTC (first run of the current streak)
- Job / step: `monitor` → `Check LLM error rates in Axiom`
- Likely cause: llm-error-monitor: openrouter | deepseek/deepseek-v4-flash | stage=country-intel-brief: 2/3 (66.7% >= 10.0% threshold) (2026-12-26T00:29:10.543Z..2026-12-26T04:29:10.543Z)

<details><summary>End of the job log</summary>

```
branch 'main' set up to track 'origin/main'.
7a28fd43219557d476c368ea00bfda32999b90ad
Found in cache @ /opt/hostedtoolcache/node/24.24.0/x64
node: v24.24.0
npm: 11.21.3
yarn: 1.22.22
llm-error-monitor: 8/566 (1.41%) errors across 17 buckets in 2026-12-26T00:29:10.543Z..2026-12-26T04:29:10.543Z (threshold 10.0%)
##[error]llm-error-monitor: openrouter | google/gemini-3.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [length:4] (2026-12-26T00:29:10.543Z..2026-12-26T04:29:10.543Z)
```

</details>

### Feed Validation (`.github/workflows/feed-validation.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/51868845829 — dark (conclusion: `failure`), 2026-12-26 00:09 UTC
- Dark since: 2026-12-26 00:09 UTC (first run of the current streak)
- Job / step: `validate` → `Run npm run test:feeds:ci`
- Likely cause: FAIL: 1 feed(s) violate the CI guardrails (allowlist drift or plaintext URL).

<details><summary>End of the job log</summary>

```
  Le Quotidien Luxembourg             | https://news.google.com/rss/search?q=site%3Alequotidien.lu+when%3A7d&hl=en-US&gl=US&ceid=US%3Aen
  CTV News                            | https://www.ctvnews.ca/arc/outboundfeeds/sitemap-news/latest/
  CP24                                | https://www.cp24.com/arc/outboundfeeds/sitemap-news/latest/
Summary: 1290 OK, 13 stale, 103 dead, 42 empty, 1 skipped
FAIL: 1 feed(s) violate the CI guardrails (allowlist drift or plaintext URL).
  Madagascar-Tribune.com | Too many redirects | https://www.madagascar-tribune.com/spip.php?page=backend
Fix shared/news-catalog.json and/or the 4 allowlist mirrors (shared/rss-allowed-domains.json, .cjs, scripts/shared/rss-allowed-domains.json, api/_rss-allowed-domains.js). vite.config.ts now imports isAllowedDomain from …
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
