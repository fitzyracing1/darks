<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 38900 · **Generated:** 2026-12-06T00:56:59.879Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-05
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-05. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/47579394238 — dark (conclusion: `failure`), 2026-12-05 22:53 UTC
- Dark since: 2026-12-05 22:53 UTC (first run of the current streak)
- Job / step: `Flutter 3` → `Test this shard's files one by one`
- Likely cause: 1327 tests passed, 10 failed, 125 skipped.

<details><summary>End of the job log</summary>

```
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workshop/workshop_preview_test.dart: real client with controlled HTTP and private cache absent or missing-mode preview capability refuses before the create POST
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workshop/workshop_preview_test.dart: real client with controlled HTTP and private cache create sends the requested mode and accepts the unchanged declaration
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workshop/workshop_preview_test.dart: real client with controlled HTTP and private cache a create response that drops the mode is unknown after exactly one POST
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workshop/workshop_preview_test.dart: real client with controlled HTTP and private cache legacy lossy text is shown first, then refresh omits its ETag and restores preview fields
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workshop/workshop_preview_test.dart: real client with controlled HTTP and private cache an unsolicited 304 cannot mark a legacy lossy copy as upgraded
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workshop/workshop_preview_test.dart: real client with controlled HTTP and private cache a current cache for a legitimate entry without an image continues to use 304
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workshop/workshop_preview_test.dart: real client with controlled HTTP and private cache dropping the legacy ETag does not drop its known withdrawal history
##[error]1327 tests passed, 10 failed, 125 skipped.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
