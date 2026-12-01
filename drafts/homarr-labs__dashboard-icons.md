<!-- dark-draft: homarr-labs/dashboard-icons -->
<!-- draft-state: ready -->
# Upstream issue draft: homarr-labs/dashboard-icons

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/homarr-labs/dashboard-icons/issues/new
- **Stars:** 9193 · **Generated:** 2026-12-01T12:54:35.103Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Main CI" workflow getting cancelled on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Main CI** workflow (`.github/workflows/docker.yml`) on `main` has been getting cancelled since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/homarr-labs/dashboard-icons/actions/runs/46611218574 — dark (conclusion: `cancelled`), 2026-12-01 08:54 UTC
- Dark since: 2026-12-01 08:48 UTC (first run of the current streak)
- Job / step: `build-images / build (arm64, ubuntu-24.04-arm)`
- Likely cause: The run was canceled by @ajnart.

<details><summary>End of the job log</summary>

```
(node:3897) [DEP0169] DeprecationWarning: `url.parse()` behavior is not standardized and prone to errors that have security implications. Use the WHATWG URL API instead. CVEs are not issued for `url.parse()` vulnerabili…
Uploaded bytes 244
Finished uploading artifact content to blob storage!
SHA256 digest of uploaded artifact zip is 5638c5db751d8d883ab5a5af6bb488ed97d7491bd41e76b45a288df42cacae8b
Finalizing artifact upload
Artifact image-digest-arm64.zip successfully finalized. Artifact ID 15468996589
Artifact image-digest-arm64 has been successfully uploaded! Final size is 244 bytes. Artifact ID is 15468996589
Artifact download URL: https://github.com/homarr-labs/dashboard-icons/actions/runs/46611218574/artifacts/15468996589
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dashboard-icons!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
