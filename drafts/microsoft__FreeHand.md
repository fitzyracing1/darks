<!-- dark-draft: microsoft/FreeHand -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/FreeHand

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/FreeHand/issues/new
- **Stars:** 12283 · **Generated:** 2026-12-16T00:52:06.672Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-15
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-15. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/FreeHand/actions/runs/49627085200 — dark (conclusion: `failure`), 2026-12-15 19:25 UTC
- Dark since: 2026-12-15 19:25 UTC (first run of the current streak)
- Job / step: `Core (ubuntu-latest, Python 3.14)` → `Run uv run --no-sync python .github/scripts/ci.py parallel --shards 3 -- uv run --no-sync pytest -q --suite=core --durations=20 --junitxml=test-results/core-shard-{shard}.xml -o faulthandler_timeout=120`
- Likely cause: 0.99s call     tests/test_runtime.py::test_api_rejected_transcript_edit_restores_last_accepted_context[resumed-edit-response.failed]

<details><summary>End of the job log</summary>

```
1.07s call     tests/test_progress_updates.py::test_opt_in_prompt_and_reminder_reach_all_providers_without_extra_calls[True-openai-chat]
1.04s call     tests/test_runtime.py::test_bash_timeout_kills_process_group
1.00s call     tests/test_mcp_redirect.py::test_a_redirect_is_reported_and_its_target_never_receives_the_credentials[307]
1.00s call     tests/test_mcp_redirect.py::test_a_redirect_is_reported_and_its_target_never_receives_the_credentials[301]
1.00s call     tests/test_providers.py::test_model_switches_a_live_session_from_gpt_to_claude_and_back
0.99s call     tests/test_runtime.py::test_api_rejected_transcript_edit_restores_last_accepted_context[resumed-edit-response.failed]
767 passed, 1 skipped, 1994 deselected in 134.45s (0:02:14)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining FreeHand!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
