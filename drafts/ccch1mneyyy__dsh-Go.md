<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 50767 · **Generated:** 2026-12-13T12:43:40.955Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow getting cancelled on main since 2026-12-12
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been getting cancelled since 2026-12-12. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/49097651608 — dark (conclusion: `cancelled`), 2026-12-13 10:20 UTC
- Dark since: 2026-12-12 16:19 UTC (first run of the current streak)
- Job / step: `engine` → `Archive as for TestFlight, and look inside`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact zip is 4140e8fe27bf6c37e1abe302b95dbd1dea8b1ee628ef857c3f149705ef9484c5
Finalizing artifact upload
Artifact ios-native-tools.zip successfully finalized. Artifact ID 16671790483
Artifact ios-native-tools has been successfully uploaded! Final size is 7423 bytes. Artifact ID is 16671790483
Artifact download URL: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/49097651608/artifacts/16671790483
Shared CoreDevice/XCTest native owner restored for these inputs; nothing to build.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
