<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9714 · **Generated:** 2026-12-17T06:42:03.659Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"
- CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`): [issue #4479](https://github.com/xberg-io/xberg/issues/4479) "bug(rtf): 1 document loses words since 965ac5e", [issue #4478](https://github.com/xberg-io/xberg/issues/4478) "bug(epub): 1 document loses words since 965ac5e", [issue #4480](https://github.com/xberg-io/xberg/issues/4480) "bug(msg): 1 document loses words since 965ac5e", [issue #4476](https://github.com/xberg-io/xberg/issues/4476) "bug(tex): 5 documents lose words since 965ac5e", [issue #4475](https://github.com/xberg-io/xberg/issues/4475) "bug(docx): 5 documents lose words since 965ac5e"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI Rust", "CI Integrations", "CI Focused PR", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49991296168 — dark (conclusion: `cancelled`), 2026-12-17 06:21 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49991296086 — dark (conclusion: `cancelled`), 2026-12-17 06:21 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49991296161 — dark (conclusion: `cancelled`), 2026-12-17 06:21 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Focused api-jobs` → `Run actions/checkout@v7`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

<details><summary>End of the job log</summary>

```
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint: 	git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/xberg/xberg/.git/
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49991296557 — dark (conclusion: `cancelled`), 2026-12-17 06:21 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Plugin bundle freshness`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49991296034 — dark (conclusion: `cancelled`), 2026-12-17 06:21 UTC
- Dark since: 2026-12-17 06:16 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios-sim)`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
