<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19775 · **Generated:** 2026-12-29T12:42:13.188Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sync LLM Models" workflow failing on develop since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sync LLM Models** workflow (`.github/workflows/sync-models.yml`) on `develop` has been failing since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/52228443456 — dark (conclusion: `failure`), 2026-12-28 05:02 UTC
- Dark since: 2026-12-28 05:02 UTC (first run of the current streak)
- Job / step: `sync` → `Fail if a sync step reported findings`
- Likely cause: A sync step exited non-zero — a provider failed to sync, the catalogue gate found a profile sending its context window as max_tokens, or the README Profiles tables could not be regenerated. See the step logs and the PR body.

<details><summary>End of the job log</summary>

```
- `llm_anthropic` — `claude-opus-5-5` (128,000 / 128,000)
- `llm_anthropic` — `claude-sonnet-5-5` (128,000 / 128,000)
### Models with `modelOutputTokens` equal to `modelTotalTokens`
Legitimate where the provider has no separate completion limit. Confirm one by adding it to `model_output_tokens.overrides`.
- `llm_deepseek` — `deepseek-flash` (393,216)
- `llm_xai` — `grok-4.20-0309-non-reasoning` (1,000,000)
- `llm_xai` — `grok-4.20-0309-reasoning` (1,000,000)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
