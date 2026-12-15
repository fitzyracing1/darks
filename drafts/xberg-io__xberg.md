<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9702 · **Generated:** 2026-12-15T00:58:23.627Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI Rust", "CI Integrations", "CI NLI Advisories", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49427998471 — dark (conclusion: `cancelled`), 2026-12-15 00:19 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest, static-embeddings link)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49427931729 — dark (conclusion: `cancelled`), 2026-12-15 00:19 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Setup Rust`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Get:24 https://packages.microsoft.com/ubuntu/26.04/prod resolute/main arm64 Packages [202 kB]
Get:22 http://us-west-2.ec2.archive.ubuntu.com/ubuntu resolute-security/multiverse amd64v3 Packages [28.7 kB]
Get:23 http://us-west-2.ec2.archive.ubuntu.com/ubuntu resolute-security/multiverse Translation-en [4024 B]
Get:25 https://packages.microsoft.com/ubuntu/26.04/prod resolute/main armhf Packages [1186 B]
Get:26 https://packages.microsoft.com/ubuntu/26.04/prod resolute/main amd64 Packages [218 kB]
Fetched 6208 kB in 1s (11.0 MB/s)
Reading package lists...
##[error]The operation was canceled.
```

</details>

### CI NLI Advisories (`.github/workflows/ci-nli-advisories.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49224057245 — dark (conclusion: `failure`), 2026-12-14 06:03 UTC
- Dark since: 2026-12-14 06:03 UTC (first run of the current streak)
- Job / step: `audit` → `Check current advisories against the leaf lock`
- Likely cause: advisories FAILED, bans ok, licenses ok, sources ok

<details><summary>End of the job log</summary>

```
   │
10 │   { id = "RUSTSEC-2026-0543", reason = "unmaintained only, no safe upgrade; chrono arrives through hf-hub's xet-client and xet-runtime with no maintained drop-in replacement yet." },
   │           ━━━━━━━━━━━━━━━━━             ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── ignore reason
   │           │
   │           no crate matched advisory criteria
[nli:audit] ERROR task failed
advisories FAILED, bans ok, licenses ok, sources ok
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49427999033 — dark (conclusion: `cancelled`), 2026-12-15 00:19 UTC
- Dark since: 2026-12-15 00:17 UTC (first run of the current streak)
- Job / step: `AI governance validation` → `Install Python and Node`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

<details><summary>End of the job log</summary>

```
c099d8e80bc5c019a7ce29f2cf0b7f1355be1513
##[start-action display=Restore mise config;id=__xberg-io_actions.__run]
##[end-action id=__xberg-io_actions.__run;outcome=skipped;conclusion=skipped;duration_ms=0]
##[start-action display=Prepare mise environment;id=__xberg-io_actions.env]
Found ./mise.lock; installing with MISE_LOCKED=1
##[end-action id=__xberg-io_actions.env;outcome=success;conclusion=success;duration_ms=21]
##[start-action display=Install mise and tools;id=__xberg-io_actions.__jdx_mise-action]
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49427998539 — dark (conclusion: `cancelled`), 2026-12-15 00:19 UTC
- Dark since: 2026-12-15 00:17 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
