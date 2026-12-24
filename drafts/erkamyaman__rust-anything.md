<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 18199 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Published documentation agent checks" workflow failing on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Published documentation agent checks** workflow (`.github/workflows/public-agent-checks.yml`) on `main` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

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

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
