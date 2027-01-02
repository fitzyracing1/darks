<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 238852 · **Generated:** 2027-01-02T12:36:41.080Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("release", "bot-catalog-refresh")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/53260099294 — dark (conclusion: `failure`), 2027-01-02 06:27 UTC
- Dark since: 2027-01-01 12:25 UTC (first run of the current streak)
- Job / step: `build-desktop-windows / build (arm64)` → `Build unsigned Windows desktop stage`
- Likely cause: The strategy configuration was canceled because "build-desktop-windows.build.x64" failed

<details><summary>End of the job log</summary>

```
info: it's active because: overridden by 'C:\runner\_work\opencode\opencode\packages\desktop\rust-toolchain.toml'
info: downloading component rust-std
Building OpenCode Desktop as 0.0.0-dev-1656.
profile-guided: mode=off package=opencode-desktop-library target=aarch64-pc-windows-msvc reason=non-release profile (release-thin)
share-generics: mode=on wrapper=C:\runner\_work\opencode\opencode\packages\desktop\target\rustc-wrapper\rustc-share-generics.exe
    Updating crates.io index
    Updating git repository `https://github.com/anomalyco/rune`
##[error]The operation was canceled.
```

</details>

### bot-catalog-refresh (`.github/workflows/bot-catalog-refresh.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/53272038664 — dark (conclusion: `failure`), 2027-01-02 08:25 UTC
- Dark since: 2027-01-02 08:25 UTC (first run of the current streak)
- Job / step: `generate` → `Refresh models.dev catalogs`
- Likely cause: at /home/runner/work/opencode/opencode/packages/ai/script/catalog.ts:594:36 (packages/ai/script/catalog.ts:594)

<details><summary>End of the job log</summary>

```
591 |       groups.set(api.name, [...(groups.get(api.name) ?? []), line])
592 |     }
593 |   }
594 |   if (groups.size === 0) throw new Error(`Generated empty catalog for "${provider}" from ${source}`)
                                         ^
error: Generated empty catalog for "elevenlabs" from https://models.dev/experimental/v2.0/api.json
      at /home/runner/work/opencode/opencode/packages/ai/script/catalog.ts:594:36
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
