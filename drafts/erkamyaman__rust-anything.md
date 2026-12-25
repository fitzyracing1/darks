<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 18282 · **Generated:** 2026-12-25T00:48:58.062Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Published documentation agent checks", "CI", "contributor cards")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Published documentation agent checks (`.github/workflows/public-agent-checks.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/51516399749 — dark (conclusion: `failure`), 2026-12-24 05:17 UTC
- Dark since: 2026-12-21 05:19 UTC (first run of the current streak)
- Job / step: `verify` → `Run node website/scripts/agents/check.mjs https://rustanything.ai`
- Likely cause: SyntaxError: Unexpected token '<', "<!doctype "... is not valid JSON

<details><summary>End of the job log</summary>

```
SyntaxError: Unexpected token '<', "<!doctype "... is not valid JSON
    at JSON.parse (<anonymous>)
    at parseJSONFromBytes (node:internal/deps/undici/undici:4479:19)
    at successSteps (node:internal/deps/undici/undici:7134:27)
    at readAllBytes (node:internal/deps/undici/undici:6051:13)
    at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
Node.js v24.24.0
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/51665096676 — dark (conclusion: `failure`), 2026-12-24 20:52 UTC
- Dark since: 2026-12-24 10:09 UTC (first run of the current streak)
- Job / step: `macos` → `Run actions/setup-java@v6`
- Likely cause: <!doctype html>

<details><summary>End of the job log</summary>

```
  /Users/runner/hostedtoolcache/Ruby/3.4.13/arm64/bin
[command]/Users/runner/hostedtoolcache/Ruby/3.4.13/arm64/bin/ruby --version
ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [arm64-darwin24]
Took   0.07 seconds
Using Bundler shipped with ruby-3.4.13
Took   0.00 seconds
Trying to resolve the latest version from remote
##[error]HTTP 403: Permission denied or access restricted.
```

</details>

### contributor cards (`.github/workflows/contributor-cards.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/51665096715 — dark (conclusion: `failure`), 2026-12-24 20:52 UTC
- Dark since: 2026-12-24 20:52 UTC (first run of the current streak)
- Job / step: `cards` → `Refresh cards`
- Likely cause: warning: no permission to edit https://github.com/erkamyaman/rust-anything/discussions/1508#discussioncomment-20141906, left as is

<details><summary>End of the job log</summary>

```
warning: no permission to edit https://github.com/erkamyaman/rust-anything/discussions/1508#discussioncomment-20141970, left as is
warning: no permission to edit https://github.com/erkamyaman/rust-anything/discussions/1508#discussioncomment-20141971, left as is
warning: no permission to edit https://github.com/erkamyaman/rust-anything/discussions/1508#discussioncomment-20160750, left as is
warning: no permission to edit https://github.com/erkamyaman/rust-anything/discussions/1508#discussioncomment-20259655, left as is
warning: no permission to edit https://github.com/erkamyaman/rust-anything/discussions/1508#discussioncomment-20141976, left as is
warning: no permission to edit https://github.com/erkamyaman/rust-anything/discussions/1508#discussioncomment-20141987, left as is
warning: no permission to edit https://github.com/erkamyaman/rust-anything/discussions/1508#discussioncomment-20141906, left as is
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
