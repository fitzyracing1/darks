<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 32342 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-02. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/47236437399 — dark (conclusion: `cancelled`), 2026-12-04 00:27 UTC
- Dark since: 2026-12-02 03:57 UTC (first run of the current streak)
- Job / step: `frontend-typecheck` → `Type-check frontend`
- Likely cause: Canceling since a higher priority waiting request for CI-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Cache hit for: node-cache-Linux-x64-pnpm-d8836fdb8409318272cf469af0f5424b1885505f38b239473270fe49214a6645
Received 96468992 of 148588344 (64.9%), 91.7 MBs/sec
Received 148588344 of 148588344 (100.0%), 95.4 MBs/sec
Cache Size: ~142 MB (148588344 B)
[command]/usr/bin/tar -xf /home/runner/work/_temp/ee7e8443-bd75-41e3-8d40-b46d90df8c11/cache.tzst -P -C /home/runner/work/dbx/dbx --use-compress-program unzstd
Cache restored successfully
Cache restored from key: node-cache-Linux-x64-pnpm-d8836fdb8409318272cf469af0f5424b1885505f38b239473270fe49214a6645
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
