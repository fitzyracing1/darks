<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 95978 · **Generated:** 2026-12-22T06:43:13.671Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("LLM Error Monitor", "Sentry Autofix (shadow)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### LLM Error Monitor (`.github/workflows/llm-error-monitor.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/50972490078 — dark (conclusion: `failure`), 2026-12-22 04:29 UTC
- Dark since: 2026-12-22 00:41 UTC (first run of the current streak)
- Job / step: `monitor` → `Check LLM error rates in Axiom`
- Likely cause: llm-error-monitor: openrouter | google/gemini-3.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [length:3] (2026-12-22T00:30:14.019Z..2026-12-22T04:30:14.019Z)

<details><summary>End of the job log</summary>

```
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
7f892c7538a15f069f9f9283e2d8c6c2ff46c1de
Found in cache @ /opt/hostedtoolcache/node/24.24.0/x64
node: v24.24.0
npm: 11.21.3
yarn: 1.22.22
##[error]llm-error-monitor: openrouter | google/gemini-3.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [length:3] (2026-12-22T00:30:14.019Z..2026-12-22T04:30:14.019Z)
```

</details>

### Sentry Autofix (shadow) (`.github/workflows/sentry-autofix.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/50983791841 — dark (conclusion: `failure`), 2026-12-22 05:45 UTC
- Dark since: 2026-12-22 05:45 UTC (first run of the current streak)
- Job / step: `triage (WORLDMONITOR-1N6, 7911510881, error, new)` → `Create the sandbox accounts`
- Likely cause: autofix-test can reach the network.

<details><summary>End of the job log</summary>

```
Removing credentials config '/home/runner/work/_temp/git-credentials-aab26f6f-fd67-4667-a8d3-b32d319eb518.config'
Found in cache @ /opt/hostedtoolcache/node/24.24.0/x64
node: v24.24.0
npm: 11.21.3
yarn: 1.22.22
added 2 packages in 5s
2.1.327 (Claude Code)
##[error]autofix-test can reach the network.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
