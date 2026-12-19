<!-- dark-draft: alesha-pro/llm.asm -->
<!-- draft-state: ready -->
# Upstream issue draft: alesha-pro/llm.asm

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/alesha-pro/llm.asm/issues/new
- **Stars:** 8920 · **Generated:** 2026-12-19T00:47:18.152Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/alesha-pro/llm.asm/actions/runs/50129159288 — dark (conclusion: `cancelled`), 2026-12-17 18:42 UTC
- Dark since: 2026-12-17 18:41 UTC (first run of the current streak)
- Job / step: `ARMv8-A math and Q8_0 (Cortex-A72, QEMU)` → `Install AArch64 binutils, Clang, LLD and user-mode emulator`
- Likely cause: The job has exceeded the maximum execution time of 5m0s

<details><summary>End of the job log</summary>

```
Get:12 http://azure.archive.ubuntu.com/ubuntu resolute-updates/main amd64v3 binutils-common amd64 2.46-3ubuntu2.2 [222 kB]
Get:13 http://azure.archive.ubuntu.com/ubuntu resolute-updates/main amd64v3 libsframe3 amd64 2.46-3ubuntu2.2 [21.8 kB]
Get:14 http://azure.archive.ubuntu.com/ubuntu resolute/universe amd64v3 clang amd64 1:21.1.6-71 [3904 B]
Get:15 http://azure.archive.ubuntu.com/ubuntu resolute/universe amd64v3 lld amd64 1:21.1.6-71 [3524 B]
Get:16 http://azure.archive.ubuntu.com/ubuntu resolute-updates/main amd64v3 ubuntu-helper-virt-hwe all 1:10.2.1+ds-1ubuntu4.4 [46.6 kB]
Get:17 http://azure.archive.ubuntu.com/ubuntu resolute-updates/main amd64v3 ubuntu-virt amd64 1:10.2.1+ds-1ubuntu3.4 [41.2 kB]
Get:18 http://azure.archive.ubuntu.com/ubuntu resolute-updates/universe amd64v3 qemu-user amd64 1:10.2.1+ds-1ubuntu3.4 [14.8 MB]
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining llm.asm!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
