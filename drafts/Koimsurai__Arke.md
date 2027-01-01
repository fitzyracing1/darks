<!-- dark-draft: Koimsurai/Arke -->
<!-- draft-state: ready -->
# Upstream issue draft: Koimsurai/Arke

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Koimsurai/Arke/issues/new
- **Stars:** 33979 · **Generated:** 2027-01-01T06:43:25.223Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "ci" workflow failing on main since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **ci** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Koimsurai/Arke/actions/runs/53022226988 — dark (conclusion: `failure`), 2026-12-31 19:05 UTC
- Dark since: 2026-12-28 19:05 UTC (first run of the current streak)
- Job / step: `licenses · advisories · bans` → `Run EmbarkStudios/cargo-deny-action@bb119f768ea239e765aeaef5769558d4f21213aa`
- Likely cause: advisories FAILED, bans ok, licenses ok, sources ok

<details><summary>End of the job log</summary>

```
          ├── zvariant v5.15.1 (*)
          └── zvariant_utils v4.2.0
              ├── zbus_macros v5.19.0 (*)
              ├── zvariant v5.15.1 (*)
              └── zvariant_derive v5.15.1
                  └── zvariant v5.15.1 (*)
advisories FAILED, bans ok, licenses ok, sources ok
RUSTSEC-2026-0724: still waiting for accesskit_unix, whose newest release takes zbus 5
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Arke!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
