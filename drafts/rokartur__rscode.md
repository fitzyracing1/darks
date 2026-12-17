<!-- dark-draft: rokartur/rscode -->
<!-- draft-state: ready -->
# Upstream issue draft: rokartur/rscode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rokartur/rscode/issues/new
- **Stars:** 12312 · **Generated:** 2026-12-17T12:38:58.365Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/50021084030 — dark (conclusion: `failure`), 2026-12-17 09:30 UTC
- Dark since: 2026-12-17 09:30 UTC (first run of the current streak)
- Job / step: `test (macos arm64)` → `cargo test`
- Likely cause: test result: ok. 65 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.66s

<details><summary>End of the job log</summary>

```
test tree::tests::tree_and_grammar_cross_threads ... ok
test tree::tests::viewport_guess_tokenizes_content_after_its_context ... ok
test tree::tests::grammars_load ... ok
test tree::tests::keystrokes_at_a_line_start_in_a_large_ini_document_retokenize_only_their_section ... ok
error: 1 target failed:
    `-p files --lib`
test result: ok. 65 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.66s
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rscode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
