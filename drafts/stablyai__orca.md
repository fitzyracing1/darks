<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 194471 · **Generated:** 2026-12-19T00:47:18.152Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Cloud Verify" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Cloud Verify** workflow (`.github/workflows/cloud-verify.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/50406666608 — dark (conclusion: `failure`), 2026-12-18 23:01 UTC
- Dark since: 2026-12-18 23:01 UTC (first run of the current streak)
- Job / step: `Secret scan` → `Scan the single-commit Cloud snapshot with TruffleHog`
- Likely cause: 2026-12-18T23:04:54Z	info-0	trufflehog	finished scanning	{"chunks": 583, "bytes": 3398633, "verified_secrets": 0, "unverified_secrets": 1, "scan_duration": "522.836335ms", "trufflehog_version": "3.90.8", "verification_c…

<details><summary>End of the job log</summary>

```
Decoder Type: PLAIN
Raw result: 90fbedd016aef8b782982a2a6a015fa4087bf28c
Rotation_guide: https://howtorotate.com/docs/tutorials/github/
Version: 1
File: /repo/cloud/pnpm-lock.yaml
Line: 68
2026-12-18T23:04:54Z	info-0	trufflehog	finished scanning	{"chunks": 583, "bytes": 3398633, "verified_secrets": 0, "unverified_secrets": 1, "scan_duration": "522.836335ms", "trufflehog_version": "3.90.8", "verification_c…
##[error]Process completed with exit code 183.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
