<!-- dark-draft: isaacs/node-glob -->
<!-- draft-state: ready -->
# Upstream issue draft: isaacs/node-glob

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/isaacs/node-glob/issues/new
- **Stars:** 8714 · **Generated:** 2026-12-03T18:47:38.098Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/isaacs/node-glob/actions/runs/46469467772 — dark (conclusion: `failure`), 2026-11-30 17:06 UTC
- Dark since: 2026-11-30 17:06 UTC (first run of the current streak)
- Job / step: `build (24.x, macos-latest, bash)` → `Run Tests`
- Likely cause: expected the promise to reject, but it resolved (test/iterate.ts:268)

<details><summary>End of the job log</summary>

```
⚡ Done in 25ms
  dist/esm/index.min.js       70.4kb
  dist/esm/index.min.js.map  409.0kb
⚡ Done in 19ms
> glob@15.0.0 test
> ubq
ubq: node 24.22.3, darwin arm64, ubq
##[error]expected the promise to reject, but it resolved
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining node-glob!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
