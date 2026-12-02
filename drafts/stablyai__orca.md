<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 150120 · **Generated:** 2026-12-02T06:59:43.589Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46827449017 — dark (conclusion: `failure`), 2026-12-02 06:47 UTC
- Dark since: 2026-12-01 01:02 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.82 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded orcad-qualified-template-v2-github-hosted-0b1adc21502f4278b6722f815160fefe9b57502c-7253d35f3ee5deb136255c65f71864ce98c5dbb7-20261201 (41966874 B, idle 8 h)
Deleting superseded orcad-qualified-template-v2-github-hosted-0b1adc21502f4278b6722f815160fefe9b57502c-158594c28cf0dfe1830ecf86d928cf9750d06980-20261201 (42153623 B, idle 9 h)
Deleting superseded setup-ruby-bundler-cache-v6-ubuntu-26.04-x64-ruby-3.3.14-wd-/home/runner/work/orca/orca/mobile-with--without--only--Gemfile.lock-9c87068786f338ae0c52e0a7398595b1135d1a45aa0d688157298bf706d28580 (3656…
Deleting superseded setup-ruby-bundler-cache-v6-macos-18-arm64-ruby-3.3.14-wd-/Users/runner/work/orca/orca/mobile-with--without--only--Gemfile.lock-9c87068786f338ae0c52e0a7398595b1135d1a45aa0d688157298bf706d28580 (26812…
Removed 91 superseded main caches (1.77 GB)
##[warning]8 live main caches (0.34 GB) share family orcad-qualified-template-v2-github-hosted
Cache usage after sweep: 7.82 GB
##[error]Actions cache usage 7.82 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
