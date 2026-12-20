<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 67097 · **Generated:** 2026-12-20T18:37:50.633Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50656981810 — dark (conclusion: `cancelled`), 2026-12-20 17:30 UTC
- Dark since: 2026-12-17 03:32 UTC (first run of the current streak)
- Job / step: `engine` → `Call the browser and system tools inside the app`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
screen {} 200 2096ms ok
type {"screen":"s13","id":37,"text":"wifi"} 200 18370ms ok
screen {} 200 2159ms ok
key {"screen":"s15","key":"home"} 200 6786ms ok
apps {} 200 14ms ok
nonsense {} 200 6ms error: 没有这个工具：nonsense
done in 88191 ms
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50661145953 — dark (conclusion: `failure`), 2026-12-20 18:09 UTC
- Dark since: 2026-12-19 21:11 UTC (first run of the current streak)
- Job / step: `Flutter 0` → `Test this shard's files one by one`
- Likely cause: 1697 tests passed, 1 failed, 2 skipped.

<details><summary>End of the job log</summary>

```
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: letting go of the local record an unknown result with its dialog and its refusal fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: letting go of the local record a result with its record kept with its dialog and its refusal fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type disclosure fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type form with every error fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type packed result fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type unknown result fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: theme source prefills description, tags, bilingual title, category, and allows recommended tag chips
##[error]1697 tests passed, 1 failed, 2 skipped.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
