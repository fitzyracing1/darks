<!-- dark-draft: storytold/wordcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/wordcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/wordcraft/issues/new
- **Stars:** 18969 · **Generated:** 2026-12-04T18:40:59.978Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Printing (`.github/workflows/printing.yml`): [issue #7100](https://github.com/storytold/wordcraft/issues/7100) "WordCraft – Duplex Printing Fails on Windows 11 with Print Helper Error", [issue #7072](https://github.com/storytold/wordcraft/issues/7072) "Grayscale printing option is ignored; document prints in color on Linux (Ubuntu 26.10)"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Release" workflow getting cancelled on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Release** workflow (`.github/workflows/release.yml`) on `main` has been getting cancelled since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/storytold/wordcraft/actions/runs/47257493603 — dark (conclusion: `cancelled`), 2026-12-04 03:13 UTC
- Dark since: 2026-12-03 03:16 UTC (first run of the current streak)
- Job / step: `release / FreeBSD aarch64` → `Build and package`
- Likely cause: The job has exceeded the maximum execution time of 5h0m0s

<details><summary>End of the job log</summary>

```
warning: wordcraft-ui-egui@0.20.0: craft-fonts: /home/runner/work/wordcraft/wordcraft/craft-i18n/locales/zh-hant/wordcraft.tsv has 885 characters no embedded face covers (繁體中文全部（無 …); system fonts will draw them.
   Compiling egui_extras v0.37.0 (https://github.com/storytold/egui.git?rev=399fc6e0ea65059e37de680f11ebbd177bf7d4ff#399fc6e0)
   Compiling craft-mcp-server v0.1.0 (https://github.com/storytold/craft-libs?rev=5299d8d97dc04648dff735d1bd6f60bd18f10b35#5299d8d9)
   Compiling wordcraft-mcp v0.20.0 (/home/runner/work/wordcraft/wordcraft/crates/mcp)
   Compiling wordcraft-validate v0.20.0 (/home/runner/work/wordcraft/wordcraft/crates/validate)
   Compiling craft-nightly v0.1.0 (https://github.com/storytold/craft-libs?rev=5299d8d97dc04648dff735d1bd6f60bd18f10b35#5299d8d9)
   Compiling wordcraft-cli v0.20.0 (/home/runner/work/wordcraft/wordcraft/apps/wordcraft-cli)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining wordcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
