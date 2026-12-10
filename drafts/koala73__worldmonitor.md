<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 91856 · **Generated:** 2026-12-10T01:02:44.760Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "LLM Error Monitor" workflow failing on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **LLM Error Monitor** workflow (`.github/workflows/llm-error-monitor.yml`) on `main` has been failing since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/48443729022 — dark (conclusion: `failure`), 2026-12-10 00:53 UTC
- Dark since: 2026-12-09 20:32 UTC (first run of the current streak)
- Job / step: `monitor` → `Check LLM error rates in Axiom`
- Likely cause: llm-error-monitor: openrouter | deepseek/deepseek-v4-flash | stage=chat-analyst: 2/9 (22.2% >= 10.0% threshold) (2026-12-09T20:53:55.362Z..2026-12-10T00:53:55.362Z)

<details><summary>End of the job log</summary>

```
branch 'main' set up to track 'origin/main'.
403ff9b5fee7d496f4ecc4c3a2e3fffea5b87d66
Found in cache @ /opt/hostedtoolcache/node/24.22.3/x64
node: v24.22.3
npm: 11.19.1
yarn: 1.22.22
llm-error-monitor: 3/796 (0.38%) errors across 15 buckets in 2026-12-09T20:53:55.362Z..2026-12-10T00:53:55.362Z (threshold 10.0%)
##[error]llm-error-monitor: openrouter | deepseek/deepseek-v4-flash | stage=chat-analyst: 2/9 (22.2% >= 10.0% threshold) (2026-12-09T20:53:55.362Z..2026-12-10T00:53:55.362Z)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
