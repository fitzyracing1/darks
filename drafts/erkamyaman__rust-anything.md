<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 18520 · **Generated:** 2026-12-27T12:38:10.107Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Published documentation agent checks", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Published documentation agent checks (`.github/workflows/public-agent-checks.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/52061828314 — dark (conclusion: `failure`), 2026-12-27 05:18 UTC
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

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/52107287876 — dark (conclusion: `cancelled`), 2026-12-27 12:17 UTC
- Dark since: 2026-12-26 23:11 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
