<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28864 · **Generated:** 2026-12-05T06:43:45.518Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Downstream smoke", "Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Downstream smoke (`.github/workflows/run-downstream-smoke.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/47468056931 — dark (conclusion: `failure`), 2026-12-05 02:31 UTC
- Dark since: 2026-12-05 02:31 UTC (first run of the current streak)
- Job / step: `pydantic-ai test suite` → `Run pydantic-ai's MCP tests`
- Likely cause: 2 failed

<details><summary>End of the job log</summary>

```
│  tests/test…  │  TestMCPToo…  │  861          │  893         │  TimeoutErr…  │
└───────────────┴───────────────┴───────────────┴──────────────┴───────────────┘
Results (634.15s):
         2 failed
       261 passed
         2 skipped
         1 deselected
##[error]Process completed with exit code 1.
```

</details>

### Tests (`.github/workflows/run-tests.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/47486073044 — dark (conclusion: `failure`), 2026-12-05 05:53 UTC
- Dark since: 2026-12-05 05:53 UTC (first run of the current streak)
- Job / step: `Tests: Python 3.11 on windows-latest` → `Run unit tests`
- Likely cause: = 1 failed, 12289 passed, 83 skipped, 3 xfailed, 143 warnings in 224.39s (0:03:44) =

<details><summary>End of the job log</summary>

```
1.01s call     tests/utilities/json_schema_type/test_generated_classes.py::TestClassCache::test_classes_referencing_a_large_definition_are_charged_for_it[False]
1.01s teardown tests/test_floor_receiver.py::test_bad_signature_other_repo_and_unknown_events_write_nothing
1.00s teardown tests/test_floor_receiver.py::test_prefect_run_needs_the_token_and_publishes_only_safe_fields
1.00s teardown tests/test_floor_receiver.py::test_signed_event_is_written_at_once
=========================== short test summary info ===========================
FAILED tests/events/test_sources.py::test_a_slow_lease_answer_does_not_let_two_replicas_run_a_source - assert not True
= 1 failed, 12289 passed, 83 skipped, 3 xfailed, 143 warnings in 224.39s (0:03:44) =
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
