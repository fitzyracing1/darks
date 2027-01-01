<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 10154 · **Generated:** 2027-01-01T18:36:02.392Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Offline profile" workflow failing on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Offline profile** workflow (`.github/workflows/offline-profile.yml`) on `main` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/53174626639 — dark (conclusion: `failure`), 2027-01-01 17:39 UTC
- Dark since: 2027-01-01 17:39 UTC (first run of the current streak)
- Job / step: `Offline profile holds with the internet one hop away` → `Pull the model into the connected stack's volume`
- Likely cause: Error: context deadline exceeded

<details><summary>End of the job log</summary>

```
pulling c5396e06af29: 100% ▕██████████████████▏ 397 MB
pulling 66b9ea09bd5b: 100% ▕██████████████████▏   68 B
pulling eb4402837c78: 100% ▕██████████████████▏ 1.5 KB                         pulling manifest
pulling c5396e06af29: 100% ▕██████████████████▏ 397 MB
pulling 66b9ea09bd5b: 100% ▕██████████████████▏   68 B
pulling eb4402837c78: 100% ▕██████████████████▏ 1.5 KB
Error: context deadline exceeded
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
