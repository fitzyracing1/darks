<!-- dark-draft: reactive-resume/reactive-resume -->
<!-- draft-state: ready -->
# Upstream issue draft: reactive-resume/reactive-resume

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/reactive-resume/reactive-resume/issues/new
- **Stars:** 46941 · **Generated:** 2026-12-25T06:43:14.180Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Mobile release" workflow failing on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Mobile release** workflow (`.github/workflows/mobile-release.yml`) on `main` has been failing since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/reactive-resume/reactive-resume/actions/runs/51535754354 — dark (conclusion: `failure`), 2026-12-24 07:25 UTC
- Dark since: 2026-12-23 13:01 UTC (first run of the current streak)
- Job / step: `Upload to TestFlight` → `Upload signed binary`
- Likely cause: [Application Loader Error Output]: The call to the altool completed with a non-zero exit status: 1. This indicates a failure.

<details><summary>End of the job log</summary>

```
+------+---------------------------+-------------+
[23:35:37]: fastlane finished with errors
[!] Error uploading ipa file:
 [Application Loader Error Output]: [ContentDelivery.Uploader.7BF4CD1C00]
[Application Loader Error Output]: [altool.7BF4CD1C00] Invalid Pre-Release Train. The train version '1.0.3' is closed for new build submissions (90186) n/a (ID: AR5BLA4QPIQRHM4VGU3OCCG4ZM)
[Application Loader Error Output]: [altool.main] ExitFailure (31)
[Application Loader Error Output]: The call to the altool completed with a non-zero exit status: 1. This indicates a failure.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining reactive-resume!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
