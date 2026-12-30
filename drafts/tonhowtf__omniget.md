<!-- dark-draft: tonhowtf/omniget -->
<!-- draft-state: ready -->
# Upstream issue draft: tonhowtf/omniget

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tonhowtf/omniget/issues/new
- **Stars:** 15135 · **Generated:** 2026-12-30T00:49:43.865Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Security" workflow failing on main since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Security** workflow (`.github/workflows/security.yml`) on `main` has been failing since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/tonhowtf/omniget/actions/runs/52241102953 — dark (conclusion: `failure`), 2026-12-28 06:38 UTC
- Dark since: 2026-12-28 06:38 UTC (first run of the current streak)
- Job / step: `RustSec advisories (src-tauri)` → `Run EmbarkStudios/cargo-deny-action@bb119f768ea239e765aeaef5769558d4f21213aa`
- Likely cause: advisories FAILED

<details><summary>End of the job log</summary>

```
          │   ├── omniget v1.0.5 (*)
          │   ├── tauri v2.13.1 (*)
          │   ├── tauri-runtime v2.13.1 (*)
          │   ├── tauri-runtime-wry v2.14.0 (*)
          │   └── wry v0.58.2
          │       └── tauri-runtime-wry v2.14.0 (*)
          └── wry v0.58.2 (*)
advisories FAILED
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining omniget!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
