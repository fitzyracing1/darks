<!-- dark-draft: reactive-resume/reactive-resume -->
<!-- draft-state: ready -->
# Upstream issue draft: reactive-resume/reactive-resume

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/reactive-resume/reactive-resume/issues/new
- **Stars:** 46689 · **Generated:** 2026-12-17T18:36:26.750Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Mobile release" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Mobile release** workflow (`.github/workflows/mobile-release.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/reactive-resume/reactive-resume/actions/runs/50040172056 — dark (conclusion: `failure`), 2026-12-17 11:16 UTC
- Dark since: 2026-12-17 08:46 UTC (first run of the current streak)
- Job / step: `Build ios` → `Build signed binary`
- Likely cause: The strategy configuration was canceled because "build.android" failed

<details><summary>End of the job log</summary>

```
[05:49:03]: ▸     export DEPLOYMENT_TARGET_SUGGESTED_VALUES\=15.0\ 15.1\ 15.2\ 15.3\ 15.4\ 15.5\ 15.6\ 16.0\ 16.1\ 16.2\ 16.3\ 16.4\ 16.5\ 16.6\ 17.0\ 17.1\ 17.2\ 17.3\ 17.4\ 17.5\ 17.6\ 18.0\ 18.1\ 18.2\ 18.3\ 18.4\ 18…
[05:49:03]: ▸     export DERIVED_FILES_DIR\=/Users/runner/Library/Developer/Xcode/DerivedData/ReactiveResume-gfzewyivvwkvegaapjjvejvnvuse/Build/Intermediates.noindex/ArchiveIntermediates/ReactiveResume/IntermediateBuild…
[05:49:03]: ▸     export DERIVED_FILE_DIR\=/Users/runner/Library/Developer/Xcode/DerivedData/ReactiveResume-gfzewyivvwkvegaapjjvejvnvuse/Build/Intermediates.noindex/ArchiveIntermediates/ReactiveResume/IntermediateBuildF…
[05:49:03]: ▸     export DERIVED_SOURCES_DIR\=/Users/runner/Library/Developer/Xcode/DerivedData/ReactiveResume-gfzewyivvwkvegaapjjvejvnvuse/Build/Intermediates.noindex/ArchiveIntermediates/ReactiveResume/IntermediateBui…
[05:49:03]: ▸     export DERIVE_MACCATALYST_PRODUCT_BUNDLE_IDENTIFIER\=NO
[05:49:03]: ▸     export DEVELOPER_APPLICATIONS_DIR\=/Volumes/XC271/Xcode_27.1.app/Contents/Developer/Applications
[05:49:03]: ▸     export DEVELOPER_BIN_DIR\=/Volumes/XC271/Xcode_27.1.app/Contents/Developer/usr/bin
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining reactive-resume!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
