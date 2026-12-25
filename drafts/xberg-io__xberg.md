<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9739 · **Generated:** 2026-12-25T00:48:58.062Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51647693330 — dark (conclusion: `failure`), 2026-12-24 18:53 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04-arm)` → `Run clippy`
- Likely cause: writing '&Vec' instead of '&[_]' involves a new object where a slice will do (crates/xberg-native-pdf/src/document/open.rs:33)

<details><summary>End of the job log</summary>

```
    Checking mio v1.2.5
    Checking errno v0.3.15
   Compiling tokio-macros v2.7.2
    Checking signal-hook-registry v1.4.9
    Checking socket2 v0.6.5
    Checking tokio v1.54.2
error: writing `&Vec` instead of `&[_]` involves a new object where a slice will do
##[error]  --> crates/xberg-native-pdf/src/document/open.rs:33:41
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51647693333 — dark (conclusion: `failure`), 2026-12-24 18:53 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (elixir)` → `Run e2e tests`
- Likely cause: [elixir:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[elixir]
[elixir] ..............
[elixir] Finished in 4.0 seconds (0.9s async, 3.0s sync)
[elixir] 115 tests, 4 failures
ERROR test failed: elixir — Command failed: cd e2e/elixir && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && XBERG_BUILD=1 mix test (env: LD_LIBRARY_PATH…
ERROR Command failed: cd e2e/elixir && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && XBERG_BUILD=1 mix test (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIV…
[elixir:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51647693382 — dark (conclusion: `failure`), 2026-12-24 18:53 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Java (spring-ai)` → `Test spring-ai against the local Maven repository`
- Likely cause: [integrations:ci:test:java] ERROR task failed

<details><summary>End of the job log</summary>

```
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[integrations:ci:test:java] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51647693427 — dark (conclusion: `failure`), 2026-12-24 18:53 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: LOST pdf/total_order_panic_1198_text_path.pdf 老丁 x1

<details><summary>End of the job log</summary>

```
LOST vendored/pdfplumber/pdf/issue-982-example.pdf experi x1
LOST vendored/pdfplumber/pdf/issue-982-example.pdf numlike x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf bers x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf ence x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf experi x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf numlike x1
CHECKED 3788 documents, 0 noisy, 302 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51647693949 — dark (conclusion: `failure`), 2026-12-24 18:53 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness` → `Verify alef-generated bindings are current`
- Likely cause: [alef:verify] ERROR task failed

<details><summary>End of the job log</summary>

```
      test_apps/zig/src/validator_management_test.zig
      of which 325 are excluded from the missing-file headings by `[crates.verify].ignore_ephemeral` (declared ephemeral and never committed; still counted in the 348 absent listed above)
    18 declared user-owned by `[workspace.ownership] user_owned` in alef.toml: not written, stamped or content-checked. Remove the pattern to hand a path back to alef (-vv lists them)
  tree walk: 11657 file(s) opened, 1044 never examined (name and extension outside the ownership walk's scan set, or not readable as text)
Crates whose generation inputs (Rust sources or alef.toml) changed since their last successful `alef generate`/`alef all` run (rerun to see which files, if any, actually changed):
  xberg
[alef:verify] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51500182070 — dark (conclusion: `failure`), 2026-12-24 03:25 UTC
- Dark since: 2026-12-24 03:25 UTC (first run of the current streak)
- Job / step: `Build the CLI` → `Build the release CLI`
- Likely cause: function 'table_paragraph_from_grpprl' is never used (crates/xberg/src/extraction/doc/papx.rs:159)

<details><summary>End of the job log</summary>

```
   Compiling org v0.3.1
   Compiling xberg-cli v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-cli)
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling minijinja v3.1.0
   Compiling clap_complete v4.6.12
error: function `list_binding_from_grpprl` is never used
##[error]   --> crates/xberg/src/extraction/doc/papx.rs:153:15
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
