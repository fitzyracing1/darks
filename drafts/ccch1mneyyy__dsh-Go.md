<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 45137 · **Generated:** 2026-12-11T06:53:18.257Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow getting cancelled on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been getting cancelled since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/48726226467 — dark (conclusion: `cancelled`), 2026-12-11 06:10 UTC
- Dark since: 2026-12-11 04:33 UTC (first run of the current streak)
- Job / step: `engine` → `Boot the simulator`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
	Waiting on Data Migration
		Reason:Running plugin com.apple.locationd.migrator (CoreLocationMigrator.migrator)
		Migration Elapsed:01:41 seconds
[2026-12-11 06:21:36 +0000] Status=2, isTerminal=NO, Elapsed=01:49.
	Waiting on Data Migration
		Reason:Running plugin com.apple.locationd.migrator (CoreLocationMigrator.migrator)
		Migration Elapsed:01:42 seconds
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
