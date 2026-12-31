<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 238098 · **Generated:** 2026-12-31T06:43:31.490Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "release" workflow failing on dev since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **release** workflow (`.github/workflows/release.yml`) on `dev` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/52871744216 — dark (conclusion: `failure`), 2026-12-31 00:36 UTC
- Dark since: 2026-12-30 18:23 UTC (first run of the current streak)
- Job / step: `build-node (darwin-arm64, blacksmith-6vcpu-macos-26)` → `Verify bundled models catalog`
- Likely cause: at /Users/runner/_work/opencode/opencode/packages/cli/script/catalog-smoke.ts:37:13 (packages/cli/script/catalog-smoke.ts:37)

<details><summary>End of the job log</summary>

```
34 | if (bundled.join("\n") !== fetched.join("\n")) {
35 |   const missing = fetched.filter((model) => !bundled.includes(model))
36 |   const extra = bundled.filter((model) => !fetched.includes(model))
37 |   throw new Error(
                 ^
error: /Users/runner/_work/opencode/opencode/packages/cli/dist/node/cli-node-darwin-arm64/bin/opencode2-node bundles a different models.dev catalog than /Users/runner/_work/_temp/in/models-catalog/api.json: missing gith…
      at /Users/runner/_work/opencode/opencode/packages/cli/script/catalog-smoke.ts:37:13
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
