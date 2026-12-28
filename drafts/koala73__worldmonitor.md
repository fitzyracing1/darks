<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 96302 · **Generated:** 2026-12-28T06:52:34.343Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("LLM Error Monitor", "Refresh Crawlable Live Pulse", "Railway Native Deploy Health")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### LLM Error Monitor (`.github/workflows/llm-error-monitor.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/52225044244 — dark (conclusion: `failure`), 2026-12-28 04:33 UTC
- Dark since: 2026-12-27 12:31 UTC (first run of the current streak)
- Job / step: `monitor` → `Check LLM error rates in Axiom`
- Likely cause: llm-error-monitor: openrouter | google/gemini-3.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [length:4] (2026-12-28T00:34:05.449Z..2026-12-28T04:34:05.449Z)

<details><summary>End of the job log</summary>

```
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
a9ba2214d72ff0a288953ae9177cdc298ffb736f
Found in cache @ /opt/hostedtoolcache/node/24.24.0/x64
node: v24.24.0
npm: 11.21.3
yarn: 1.22.22
##[error]llm-error-monitor: openrouter | google/gemini-3.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [length:4] (2026-12-28T00:34:05.449Z..2026-12-28T04:34:05.449Z)
```

</details>

### Refresh Crawlable Live Pulse (`.github/workflows/crawlable-pulse-refresh.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/52226459707 — dark (conclusion: `failure`), 2026-12-28 04:45 UTC
- Dark since: 2026-12-28 04:45 UTC (first run of the current streak)
- Job / step: `refresh` → `Verify published artifacts`
- Likely cause: "Over the current 180-day window, it is not yet clear whether World Monitor's headline forecasts beat always forecasting how often these events actually happened: a skill score of -0.08, 95% interval -0.73 to +0.25, whe…

<details><summary>End of the job log</summary>

```
      "Over the current 180-day window, it is not yet clear whether World Monitor's headline forecasts beat always forecasting how often these events actually happened: a skill score of -0.08, 95% interval -0.73 to +0.2…
      '\n' +
      'Captured 2026-12-28.\n' +
      '\n' +
      'This page does not publish confidence intervals for the log scores or the per-domain skill scores yet. Brier scores and the headline skill score carry a 95% interval, resampled by forecast family, when the scorec…
      '\n' +
      '<a id="corpus-chokepoint-methodology"></a>\n'
##[error]Process completed with exit code 1.
```

</details>

### Railway Native Deploy Health (`.github/workflows/railway-deploy-drift.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/52240289318 — dark (conclusion: `failure`), 2026-12-28 06:32 UTC
- Dark since: 2026-12-28 06:32 UTC (first run of the current streak)
- Job / step: `Railway native deployment health` → `Check Railway deployment configuration and drift`
- Likely cause: railway status --project 29419572-0b0d-437f-8e71-4fa68daf514f --environment production --json timed out after 60000ms

<details><summary>End of the job log</summary>

```
branch 'main' set up to track 'origin/main'.
a9ba2214d72ff0a288953ae9177cdc298ffb736f
Found in cache @ /opt/hostedtoolcache/node/24.24.0/x64
node: v24.24.0
npm: 11.21.3
yarn: 1.22.22
railway status --project 29419572-0b0d-437f-8e71-4fa68daf514f --environment production --json timed out after 60000ms
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
