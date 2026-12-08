<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9674 · **Generated:** 2026-12-08T12:45:02.939Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI Rust", "CI E2E", "CI Lint")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48006623933 — dark (conclusion: `failure`), 2026-12-08 06:58 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (macos-26)` → `Run tests`
- Likely cause: [rust:test:ci] ERROR task failed

<details><summary>End of the job log</summary>

```
Filesystem      Size    Used   Avail Capacity iused ifree %iused  Mounted on
/dev/disk2s5   320Gi   221Gi    76Gi    75%    2.1M  800M    0%   /System/Volumes/Data
Cargo environment:
cargo 1.100.0 (3acc79c0c 2026-11-05)
rustc 1.100.0 (0ef1bc386 2026-11-09)
Finished in 11514.04s
[rust:test:ci] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47940823392 — dark (conclusion: `failure`), 2026-12-07 23:05 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (ruby)` → `Run e2e tests`
- Likely cause: [ruby:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[ruby] Failed examples:
[ruby]
[ruby] rspec /home/runner/work/xberg/xberg/e2e/ruby/spec/pdf_page_limit_spec.rb:9 # Xberg::ExtractInputWithOptions rejects fractional PDF page limits before converting them to integers
[ruby]
ERROR test failed: ruby — Command failed: export PATH="$HOME/.rbenv/shims:$HOME/.asdf/shims:$PATH" && cd e2e/ruby && BUNDLE_PATH=vendor/bundle ruby -S bundle exec ruby -S rspec (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRI…
ERROR Command failed: export PATH="$HOME/.rbenv/shims:$HOME/.asdf/shims:$PATH" && cd e2e/ruby && BUNDLE_PATH=vendor/bundle ruby -S bundle exec ruby -S rspec (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIVATE_NETWORK, RUST_M…
[ruby:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48045574296 — dark (conclusion: `cancelled`), 2026-12-08 11:01 UTC
- Dark since: 2026-12-08 11:01 UTC (first run of the current streak)
- Job / step: `Toolchain baseline` → `Run actions/checkout@v7`
- Likely cause: The run was canceled by @Goldziher.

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

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
