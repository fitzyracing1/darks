<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 34398 · **Generated:** 2026-12-23T12:39:44.453Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/51325910612 — dark (conclusion: `cancelled`), 2026-12-23 11:54 UTC
- Dark since: 2026-12-23 06:05 UTC (first run of the current streak)
- Job / step: `frontend-typecheck` → `Type-check frontend`
- Likely cause: Canceling since a higher priority waiting request for CI-refs/heads/main exists

<details><summary>End of the job log</summary>

```
/home/runner/setup-pnpm/node_modules/.bin/store/v10
Cache hit for: node-cache-Linux-x64-pnpm-c686b89d60ae6af65ff1761a487cf6387dfdd1c028edf0c2a7a4713f2752d2d1
Received 150221348 of 150221348 (100.0%), 159.4 MBs/sec
Cache Size: ~143 MB (150221348 B)
[command]/usr/bin/tar -xf /home/runner/work/_temp/96c59221-a0e9-4ca1-8e6d-0ea56efa8ed1/cache.tzst -P -C /home/runner/work/dbx/dbx --use-compress-program unzstd
Cache restored successfully
Cache restored from key: node-cache-Linux-x64-pnpm-c686b89d60ae6af65ff1761a487cf6387dfdd1c028edf0c2a7a4713f2752d2d1
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
