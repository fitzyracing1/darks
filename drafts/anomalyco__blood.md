<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 27667 · **Generated:** 2026-12-30T18:37:12.663Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "nightly" workflow failing on dev since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **nightly** workflow (`.github/workflows/nightly.yml`) on `dev` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/52733510826 — dark (conclusion: `failure`), 2026-12-30 10:44 UTC
- Dark since: 2026-12-30 10:44 UTC (first run of the current streak)
- Job / step: `full-tests (compiler 0/4)` → `Run test shard`
- Likely cause: 66137 ms  blood.drive.drive e2e: with_timeout runs on VM and native LLVM under RT scrub

<details><summary>End of the job log</summary>

```
   90354 ms  blood.drive.fetched test_deps deriver layer uses test_caps only in test batches
   89430 ms  blood.drive.dbg_in_release: strips dbg output in release, keeps side effects and return values, warns and replays on warm and second-chance hits
   83677 ms  blood.drive.drive cli: BLOOD_CACHE_DIR inside git checkout rejects without creating files
   75546 ms  blood.drive.drive e2e: all raises its first failure on VM and native LLVM under RT scrub
   69629 ms  blood.drive.drive e2e: fork linear return values run on VM and native LLVM
   67172 ms  blood.drive.drive e2e: race_ok runs on VM and native LLVM under RT scrub
   66137 ms  blood.drive.drive e2e: with_timeout runs on VM and native LLVM under RT scrub
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining blood!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
