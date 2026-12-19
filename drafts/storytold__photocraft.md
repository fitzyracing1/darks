<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 85105 · **Generated:** 2026-12-19T06:41:04.461Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50431372740 — dark (conclusion: `failure`), 2026-12-19 02:24 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
    tools::type_tool::font_picker_recent_tests::picks_by_click_right_click_and_enter_head_the_reopened_list_newest_first
    type_missing_font_edit_alert_tests::manage_offers_the_face_family_of_a_run_sharing_a_missing_label
    type_missing_font_edit_alert_tests::manage_offers_the_face_family_of_a_run_with_no_family_label
    type_missing_font_edit_alert_tests::manage_offers_the_family_an_exact_face_draws_in_over_an_installed_label
    type_missing_font_edit_alert_tests::manage_offers_the_installed_family_a_postscript_face_resolves_to
test result: FAILED. 11999 passed; 8 failed; 5 ignored; 0 measured; 0 filtered out; finished in 2298.52s
error: test failed, to rerun pass `-p photocraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50437674875 — dark (conclusion: `cancelled`), 2026-12-19 03:27 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-gpu v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/gpu)
   Compiling kittest v0.5.0
   Compiling memory-stats v1.2.0
   Compiling open v5.4.5
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=327a96f97134fe6b677b902a02534d4583043c4c#327a96f9)
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling wat v1.263.0
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50436530904 — dark (conclusion: `failure`), 2026-12-19 03:15 UTC
- Dark since: 2026-12-16 11:46 UTC (first run of the current streak)
- Job / step: `gate / test 1/4 (artcraft-k8s-main)` → `Gate`
- Likely cause: skip  panic_hunt

<details><summary>End of the job log</summary>

```
  FAIL  test: cargo nextest run --profile ci --binaries-metadata /home/runner/_work/photocraft/photocraft/target/nextest-archive/target/nextest/binaries-metadata.json --cargo-metadata /home/runner/_work/photocraft/photo…
    test(=gpu::explicit_flags_override_environment) |
    test(=gpu::convert_and_run_honor_gpu_flag_and_preserve_stdout_protocol) |
    test(=gpu::batch_recovers_renderer_after_failed_item_and_preserves_gpu_policy) |
    test(=gpu::serve_gpu_preserves_clean_protocol_stdout_and_drains_diagnostics_to_stderr)
  ))) & (binary_id(=photocraft-automation) | binary_id(=photocraft-automation::global_state) | binary_id(=photocraft-doc) | binary_id(=photocraft-engine-paint) | binary_id(=photocraft-engine::panic_hunt) | binary_id(=ph…
  skip  panic_hunt
##[error]Process completed with exit code 1.
```

</details>

### Nix (`.github/workflows/nix.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50374247075 — dark (conclusion: `failure`), 2026-12-18 19:42 UTC
- Dark since: 2026-12-18 19:42 UTC (first run of the current streak)
- Job / step: `nix / eval` → `Check flake evaluation`
- Likely cause: error: Failed to fetch git repository 'https://github.com/storytold/craft-ai-integrations'

<details><summary>End of the job log</summary>

```
         at «builtin-flake-schemas»/flake.nix:23:11:
           22|           && app ? program
           23|           && builtins.isString app.program
             |           ^
           24|           &&
       (stack trace truncated; use '--show-trace' to show the full, detailed trace)
       error: Failed to fetch git repository 'https://github.com/storytold/craft-ai-integrations'
##[error]Process completed with exit code 1.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50432216840 — dark (conclusion: `cancelled`), 2026-12-19 02:32 UTC
- Dark since: 2026-12-19 02:32 UTC (first run of the current streak)
- Job / step: `release / Windows x64` → `Build, sign, package`
- Likely cause: The job has exceeded the maximum execution time of 3h0m0s

<details><summary>End of the job log</summary>

```
   |
60 | craft-heif = { git = "https://github.com/storytold/craft-libs", rev = "af81ae11a00df835a43ee38d31f0fbe0f3c1f2cb" }
   | ^^^^^^^^^^
   |
help: consider removing the workspace dependency `craft-heif`
warning: workspace (manifest) generated 2 warnings
    Updating git repository `https://github.com/storytold/egui.git`
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
