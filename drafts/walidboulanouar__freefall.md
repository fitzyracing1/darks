<!-- dark-draft: walidboulanouar/freefall -->
<!-- draft-state: ready -->
# Upstream issue draft: walidboulanouar/freefall

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/walidboulanouar/freefall/issues/new
- **Stars:** 16715 · **Generated:** 2026-12-16T18:33:46.139Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-16
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-16. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/walidboulanouar/freefall/actions/runs/49839181156 — dark (conclusion: `failure`), 2026-12-16 15:56 UTC
- Dark since: 2026-12-16 15:56 UTC (first run of the current streak)
- Job / step: `python-windows` → `Tests (Windows)`
- Likely cause: 3 failed, 3661 passed, 83 skipped in 354.99s (0:05:54)

<details><summary>End of the job log</summary>

```
E       AssertionError: assert '127.0.0.1:64337 (ConnectError)' in 'No local Whisper server. See Settings. No local Whisper server answers at 127.0.0.1:64337 (ConnectTimeout). Start it ...oice that stays on your Mac, pi…
tests\test_voice_local.py:348: AssertionError
=========================== short test summary info ===========================
FAILED tests/test_issue544_local_voice.py::test_push_to_talk_without_local_whisper_names_the_missing_server - AssertionError: assert 'No local Whisper server answers at 127.0.0.1:61875 (ConnectError)' in 'No local Whisp…
FAILED tests/test_ptt_overlay_fits.py::test_no_local_whisper_server_fits_and_logs_the_detail - AssertionError: assert 'No local Whisper server answers at 127.0.0.1:62716 (ConnectError)' in 'push to talk: No local Whispe…
FAILED tests/test_voice_local.py::test_no_server_message_names_only_the_loopback_host_and_port - AssertionError: assert '127.0.0.1:64337 (ConnectError)' in 'No local Whisper server. See Settings. No local Whisper server…
3 failed, 3661 passed, 83 skipped in 354.99s (0:05:54)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining freefall!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
