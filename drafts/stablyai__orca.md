<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 161238 · **Generated:** 2026-12-07T06:57:43.839Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sweep idle branch caches", "Hourly macOS Dev Build")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47766499521 — dark (conclusion: `failure`), 2026-12-07 06:46 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.11 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #59016 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd…
Deleting closed PR #58843 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd…
Deleting closed PR #58964 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd…
Deleting closed PR #58949 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd…
Deleting closed PR #56890 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd…
Removed 27 closed PR caches (0.00 GB)
Cache usage after sweep: 8.11 GB
##[error]Actions cache usage 8.11 GB exceeds the 7 GB budget
```

</details>

### Hourly macOS Dev Build (`.github/workflows/hourly-mac-build.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47760676349 — dark (conclusion: `failure`), 2026-12-07 06:02 UTC
- Dark since: 2026-12-07 06:02 UTC (first run of the current streak)
- Job / step: `orcad-template / desktop_template` → `Wait for every template qualification lane`
- Likely cause: Unhandled error: HttpError: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 8C30:BA88C:A09E0:1BE968:6B164E0F and timestamp 2026-12-07 06:11:27 UTC. For more on scraping Gi

<details><summary>End of the job log</summary>

```
      fetch: [Function: proxyFetch],
      retries: 3,
      hook: [Function: bound bound register],
      retryCount: 3
    }
  }
}
##[error]Unhandled error: HttpError: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 8C30:BA88C:A09E0:1BE968:6B164E0F and timestamp 2026-12-07 06:11:2…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
