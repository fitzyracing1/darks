<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 43207 · **Generated:** 2026-12-10T12:49:41.247Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow getting cancelled on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been getting cancelled since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/48534128711 — dark (conclusion: `cancelled`), 2026-12-10 11:18 UTC
- Dark since: 2026-12-10 09:13 UTC (first run of the current streak)
- Job / step: `engine` → `Archive as for TestFlight, and look inside`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact zip is 517718c1cf805f987a640352f7dba9a8be12bf89703361276052f0b1f97cdf50
Finalizing artifact upload
Artifact ios-native-tools.zip successfully finalized. Artifact ID 16403999717
Artifact ios-native-tools has been successfully uploaded! Final size is 7594 bytes. Artifact ID is 16403999717
Artifact download URL: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/48534128711/artifacts/16403999717
Shared CoreDevice/XCTest native owner restored for these inputs; nothing to build.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
