<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 96151 · **Generated:** 2026-12-25T00:48:58.062Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("LLM Error Monitor", "Sentry Autofix (shadow)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### LLM Error Monitor (`.github/workflows/llm-error-monitor.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/51695920901 — dark (conclusion: `failure`), 2026-12-25 00:42 UTC
- Dark since: 2026-12-24 16:28 UTC (first run of the current streak)
- Job / step: `monitor` → `Check LLM error rates in Axiom`
- Likely cause: llm-error-monitor: openrouter | google/gemini-3.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [length:4] (2026-12-24T20:42:51.609Z..2026-12-25T00:42:51.609Z)

<details><summary>End of the job log</summary>

```
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
b473c1aa5ecf196251d5b4bdd90e2ad8a0fecec8
Found in cache @ /opt/hostedtoolcache/node/24.24.0/x64
node: v24.24.0
npm: 11.21.3
yarn: 1.22.22
##[error]llm-error-monitor: openrouter | google/gemini-3.5-flash | stage=critical_signals: 4/4 (100.0% >= 10.0% threshold) [length:4] (2026-12-24T20:42:51.609Z..2026-12-25T00:42:51.609Z)
```

</details>

### Sentry Autofix (shadow) (`.github/workflows/sentry-autofix.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/51688529963 — dark (conclusion: `failure`), 2026-12-24 23:45 UTC
- Dark since: 2026-12-24 23:45 UTC (first run of the current streak)
- Job / step: `select` → `Select issues`
- Likely cause: GitHub ledger list returned HTTP 403.

<details><summary>End of the job log</summary>

```
/github/runner_temp/git-credentials-0941adea-b560-4e9a-a690-d33c6c5f1e37.config
Removing credentials config '/home/runner/work/_temp/git-credentials-0941adea-b560-4e9a-a690-d33c6c5f1e37.config'
Found in cache @ /opt/hostedtoolcache/node/24.24.0/x64
node: v24.24.0
npm: 11.21.3
yarn: 1.22.22
GitHub ledger list returned HTTP 403.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
