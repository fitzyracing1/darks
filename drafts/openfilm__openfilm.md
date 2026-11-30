<!-- dark-draft: openfilm/openfilm -->
<!-- draft-state: ready -->
# Upstream issue draft: openfilm/openfilm

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/openfilm/openfilm/issues/new
- **Stars:** 9897 · **Generated:** 2026-11-30T12:45:28.557Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "ci" workflow failing on main since 2026-11-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **ci** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-11-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/openfilm/openfilm/actions/runs/46332163329 — dark (conclusion: `failure`), 2026-11-30 00:59 UTC
- Dark since: 2026-11-27 14:23 UTC (first run of the current streak)
- Job / step: `macos / shard 1/3` → `Run node scripts/ci-test.mjs 1/3`
- Likely cause: The job has exceeded the maximum execution time of 45m0s

<details><summary>End of the job log</summary>

```
# openfilm render: /var/folders/9d/l02zfgrs7c16twd3wbpdmhkc0000gn/T/of-seekable-graded-key-IswiZp/flat.mp4: its copy graded by /var/folders/9d/l02zfgrs7c16twd3wbpdmhkc0000gn/T/of-seekable-graded-key-IswiZp/bad.cube coul…
# Subtest: a graded copy is named by its LUTs' contents: a LUT changed in place makes another; one ffmpeg can't read is said, and its clip drawn as it is
ok 46 - a graded copy is named by its LUTs' contents: a LUT changed in place makes another; one ffmpeg can't read is said, and its clip drawn as it is
  ---
  duration_ms: 5955.541542
  type: 'test'
  ...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openfilm!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
