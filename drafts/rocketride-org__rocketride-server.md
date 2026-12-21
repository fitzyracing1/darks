<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19822 · **Generated:** 2026-12-21T18:37:09.029Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- check-externals (`.github/workflows/check-externals.yml`): [issue #4699](https://github.com/rocketride-org/rocketride-server/issues/4699) "check-externals CI lane: the job token reaches the step that runs third-party packages, and a result row can start a line with ::", [issue #4523](https://github.com/rocketride-org/rocketride-server/issues/4523) "Nightly check-externals: the engine aborts on Linux importing matplotlib, so the run reports nothing", [issue #4534](https://github.com/rocketride-org/rocketride-server/issues/4534) "check-externals: read client-python's run-time dependencies from pyproject.toml, not a copied file", [issue #4553](https://github.com/rocketride-org/rocketride-server/issues/4553) "check-externals own-folder: a process of its own can install into the engine's packages when its compile succeeds"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on develop ("Sync LLM Models", "Docs")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `develop` have been dark recently. Details below, in case they're useful:

### Sync LLM Models (`.github/workflows/sync-models.yml`)

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/50732189066 — dark (conclusion: `failure`), 2026-12-21 05:02 UTC
- Dark since: 2026-12-21 05:02 UTC (first run of the current streak)
- Job / step: `sync` → `Fail if a sync step reported findings`
- Likely cause: A sync step exited non-zero — a provider failed to sync, or the catalogue gate found a profile sending its context window as max_tokens. See the step logs and the PR body.

<details><summary>End of the job log</summary>

```
- `llm_xai` — `grok-4.20-0309-non-reasoning` (1,000,000)
- `llm_xai` — `grok-4.20-0309-reasoning` (1,000,000)
- `llm_mistral` — `codestral-latest` (8,191)
- `llm_mistral` — `magistral-medium-latest` (40,000)
- `llm_mistral` — `magistral-small-latest` (40,000)
- `llm_mistral` — `mistral-medium-latest` (131,072)
- `llm_mistral` — `mistral-small-latest` (131,072)
##[error]Process completed with exit code 1.
```

</details>

### Docs (`.github/workflows/docs.yml`)

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/50851153315 — dark (conclusion: `cancelled`), 2026-12-21 16:52 UTC
- Dark since: 2026-12-21 16:09 UTC (first run of the current streak)
- Job / step: `Build documentation`
- Likely cause: Canceling since a higher priority waiting request for docs exists

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
