<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9436 · **Generated:** 2026-12-23T06:44:08.805Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Security" workflow failing on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Security** workflow (`.github/workflows/security.yml`) on `main` has been failing since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/51235355991 — dark (conclusion: `failure`), 2026-12-23 03:12 UTC
- Dark since: 2026-12-23 03:12 UTC (first run of the current streak)
- Job / step: `Trivy filesystem` → `Scan filesystem for fixable HIGH/CRITICAL`
- Likely cause: └──────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────┘

<details><summary>End of the job log</summary>

```
│          │                 │          │        │                   │               │ vulnerability ...                                        │
│          │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-145164              │
│          ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────┤
│          │ CVE-2026-145165 │          │        │                   │               │ domutils 1.3.0 before 4.1.0 contains an inefficient      │
│          │                 │          │        │                   │               │ algorithm in remov ...                                   │
│          │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-145165              │
└──────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────┘
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
