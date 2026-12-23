<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 96057 · **Generated:** 2026-12-23T06:44:08.805Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "LLM Error Monitor" workflow failing on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **LLM Error Monitor** workflow (`.github/workflows/llm-error-monitor.yml`) on `main` has been failing since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/51247412671 — dark (conclusion: `failure`), 2026-12-23 04:29 UTC
- Dark since: 2026-12-23 00:42 UTC (first run of the current streak)
- Job / step: `monitor` → `Check LLM error rates in Axiom`
- Likely cause: llm-error-monitor: openrouter | google/gemini-3.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [length:4] (2026-12-23T00:30:03.314Z..2026-12-23T04:30:03.314Z)

<details><summary>End of the job log</summary>

```
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
4d48782c574c2bf777a3f9b0a3a4426ec4a7be27
Found in cache @ /opt/hostedtoolcache/node/24.24.0/x64
node: v24.24.0
npm: 11.21.3
yarn: 1.22.22
##[error]llm-error-monitor: openrouter | google/gemini-3.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [length:4] (2026-12-23T00:30:03.314Z..2026-12-23T04:30:03.314Z)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
