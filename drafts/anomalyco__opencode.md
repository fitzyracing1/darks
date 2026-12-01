<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 230253 · **Generated:** 2026-12-01T01:12:16.654Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "check-cli-rs" workflow failing on dev since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **check-cli-rs** workflow (`.github/workflows/check-cli-rs.yml`) on `dev` has been failing since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46547221931 — dark (conclusion: `failure`), 2026-12-01 00:41 UTC
- Dark since: 2026-11-30 20:07 UTC (first run of the current streak)
- Job / step: `check` → `Run bun run check:drift`
- Likely cause: keymap: 1936 cases, 5 errors

<details><summary>End of the job log</summary>

```
drift: bun run oracle/U.6-motion.ts
oracle: U.6 16 motions x 546 instants
drift: 2 file(s) no longer match TypeScript (56.0 s):
  packages/cli-rs/crates/api-types/src/types.rs
  packages/cli-rs/crates/plugin/src/script/opencode-plugin.d.ts
drift: commit the regenerated files, or fix the Rust side if the TypeScript change was intended.
error: script "check:drift" exited with code 1
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
