<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 91655 · **Generated:** 2026-12-08T12:45:02.939Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "LLM Error Monitor" workflow failing on main since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **LLM Error Monitor** workflow (`.github/workflows/llm-error-monitor.yml`) on `main` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/48060932984 — dark (conclusion: `failure`), 2026-12-08 12:33 UTC
- Dark since: 2026-12-08 12:33 UTC (first run of the current streak)
- Job / step: `monitor` → `Check LLM error rates in Axiom`
- Likely cause: llm-error-monitor: openrouter | google/gemini-2.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [404:4] (2026-12-08T08:34:08.507Z..2026-12-08T12:34:08.507Z)

<details><summary>End of the job log</summary>

```
branch 'main' set up to track 'origin/main'.
4fa194a4b589e5d76619bf9996fa9dbf7e816c7c
Found in cache @ /opt/hostedtoolcache/node/24.22.3/x64
node: v24.22.3
npm: 11.19.1
yarn: 1.22.22
llm-error-monitor: 5/576 (0.87%) errors across 15 buckets in 2026-12-08T08:34:08.507Z..2026-12-08T12:34:08.507Z (threshold 10.0%)
##[error]llm-error-monitor: openrouter | google/gemini-2.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [404:4] (2026-12-08T08:34:08.507Z..2026-12-08T12:34:08.507Z)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
