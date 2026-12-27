<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9743 · **Generated:** 2026-12-27T00:52:20.466Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 11 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +8 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52022682471 — dark (conclusion: `cancelled`), 2026-12-26 23:08 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52022682489 — dark (conclusion: `cancelled`), 2026-12-26 23:08 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52022682470 — dark (conclusion: `cancelled`), 2026-12-26 23:08 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52022682507 — dark (conclusion: `cancelled`), 2026-12-26 23:08 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52022683011 — dark (conclusion: `cancelled`), 2026-12-26 23:08 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51890018151 — dark (conclusion: `failure`), 2026-12-26 03:24 UTC
- Dark since: 2026-12-24 03:25 UTC (first run of the current streak)
- Job / step: `Check shard 1/2` → `Read the documents of shard 1/2 and compare them with the reference`
- Likely cause: CHECKED 1894 documents, 0 noisy, 59 findings, lists in /home/runner/work/_temp/words

<details><summary>End of the job log</summary>

```
LOST vendored/pdfplumber/pdf/issue-982-example.pdf experi x1
LOST vendored/pdfplumber/pdf/issue-982-example.pdf numlike x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf bers x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf ence x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf experi x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf numlike x1
CHECKED 1894 documents, 0 noisy, 59 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52004229210 — dark (conclusion: `cancelled`), 2026-12-26 20:28 UTC
- Dark since: 2026-12-26 14:36 UTC (first run of the current streak)
- Job / step: `Docker (full)` → `Free disk space`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
Removing php8.5-gd (8.5.4-0ubuntu1.8) ...
Removing php8.5-gmp (8.5.4-0ubuntu1.8) ...
Removing php8.5-memcached (3.4.0-0ubuntu1) ...
Removing php8.5-igbinary (3.2.16-4ubuntu1) ...
Removing php8.5-imagick (3.8.0-3ubuntu1) ...
Removing php8.5-interbase (8.5.4-0ubuntu1.8) ...
Removing php8.5-intl (8.5.4-0ubuntu1.8) ...
##[error]The operation was canceled.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52022682465 — dark (conclusion: `cancelled`), 2026-12-26 23:08 UTC
- Dark since: 2026-12-26 15:13 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)` → `cargo check xberg-dart`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    Checking itertools v0.16.0
    Checking lru v0.19.2
   Compiling delegate-attr v0.3.1
    Checking fs2 v0.4.3
    Checking similar v3.3.0
    Checking jotdown v0.10.0
   Compiling xberg-dart v2.0.0-rc.1 (/Users/runner/work/xberg/xberg/packages/dart/rust)
##[error]The operation was canceled.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52022682477 — dark (conclusion: `cancelled`), 2026-12-26 23:08 UTC
- Dark since: 2026-12-26 18:26 UTC (first run of the current streak)
- Job / step: `Offline caption tooling contracts` → `Run caption export and diagnostic tests`
- Likely cause: Canceling since a higher priority waiting request for ci-scripts-refs/heads/main exists

<details><summary>End of the job log</summary>

```
                                                                         [ 52%]
tools/benchmark-harness/caption_export/tests/test_runtime_entrypoints.py . [ 53%]
...............                                                          [ 63%]
tools/benchmark-harness/caption_export/tests/test_subblock_hooks.py ...  [ 65%]
tools/benchmark-harness/caption_export/tests/test_subblock_mapping.py .. [ 66%]
..........                                                               [ 72%]
tools/benchmark-harness/caption_export/tests/test_subblock_plan.py ..... [ 76%]
##[error]The operation was canceled.
```

</details>

### AI-Rulez validation (`.github/workflows/ai-rulez-validation.yml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52004229801 — dark (conclusion: `cancelled`), 2026-12-26 20:28 UTC
- Dark since: 2026-12-26 20:28 UTC (first run of the current streak)
- Job / step: `validate / Validate AI-Rulez`
- Likely cause: The run was canceled by @Goldziher.

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52022682958 — dark (conclusion: `failure`), 2026-12-26 23:08 UTC
- Dark since: 2026-12-26 20:28 UTC (first run of the current streak)
- Job / step: `docs / Build` → `Lint prose`
- Likely cause: ╰─▶ Cannot update packageManagerDependencies with "frozen-lockfile" because the lockfile is not up to date

<details><summary>End of the job log</summary>

```
00:05:28 [starlight:pagefind] Finished building search index in 3.65s.
00:05:28 [@astrojs/sitemap] `sitemap-index.xml` created at `dist`
00:05:28 [build] 99 page(s) built in 3m 30s
00:05:28 [build] Complete!
Error: ERR_PNPM_FROZEN_LOCKFILE_WITH_OUTDATED_LOCKFILE
  × resolve package manager dependencies
  ╰─▶ Cannot update packageManagerDependencies with "frozen-lockfile" because the lockfile is not up to date
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
